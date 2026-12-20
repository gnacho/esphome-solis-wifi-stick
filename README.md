# solis-wifi-stick

ESPHome firmware for the Solis S3-WiFi-ST / S2-WL-ST WiFi stick, repurposed as a local Modbus RTU gateway for a Solis S5-EH1P6K-L hybrid inverter.

The stock stick is a Realtek RTL8710B (EMW3080) module that talks to SolisCloud. This firmware replaces the vendor cloud link with a local ESPHome device: it reads the inverter over Modbus RTU and exposes sensors and writable controls to Home Assistant. No cloud.

Based on [hn/ginlong-solis](https://github.com/hn/ginlong-solis) (GPL-3.0).

## Layout

| File | Purpose |
|-|-|
| `solis-stick-s3.yaml` | Main ESPHome config (board, UART, WiFi, OTA, packages) |
| `solis-modbus-esinv.yaml` | ESINV 33xxx read registers (PV, battery, grid, house load) |
| `solis-modbus-controls.yaml` | Writable holding registers (43xxx): modes, limits, RC |
| `solis-modbus-tou.yaml` | Time-of-Use windows and period switches |

## Hardware notes

- Module: RTL8710B, board `generic-rtl8710bx-4mb-980k`, LibreTiny **pinned to 1.10.0**. Newer LibreTiny releases fail to respond on the Modbus UART with this module; do not bump it without retesting.
- UART: 9600 8N1, TX PA23 / RX PA18, flow control PA19.
- The inverter only answers with the stick plugged into its RJ45/COM port. At night the inverter powers down and every entity goes unavailable.

## First flash (UART)

The stock firmware cannot be replaced over the air, so the first flash is done with the
stick open and powered from an external 3.3 V supply, using
[ltchiptool](https://github.com/libretiny-eu/ltchiptool). Hold TX to GND while powering up
to enter boot mode.

```sh
# 1. Back up the stock firmware first: exactly 8 MiB, and your only way back.
ltchiptool flash read RTL8710B backup.bin -d /dev/ttyUSB0

# 2. Write this firmware.
ltchiptool flash write solis-stick-s3.uf2 -d /dev/ttyUSB0
```

Keep `backup.bin` somewhere safe. After this, updates go over the air with
`esphome upload solis-stick-s3.yaml --device <ip>`. Note that `safe_mode` is deliberately
disabled in `solis-stick-s3.yaml` (see Gotchas), so a bad OTA means opening the stick
again: UART is the only recovery path.

## Read registers (33xxx)

Standard ESINV hybrid map: PV voltage/current/power, battery voltage/current/SoC/SoH/power, house consumption (33147), grid power (33263, signed: positive = import), daily and lifetime energy counters (33161-33175).

## Writable registers (43xxx)

### Energy storage control, register 43110 (bitfield)

Writing a single bit is done as read-modify-write over the whole register. Bits used here: self-use (bit 0), time-of-use (bit 1), battery wakeup (bit 3), reserve (bit 4), allow grid to charge (bit 5), feed-in priority (bit 6), peak shaving (bit 11).

### Time of Use

Two generations exist in the protocol. This inverter (HMI 4A004C / DSP 004c) uses the **V1** windows:

- 43143-43150: slot 1 charge start/end (hour, minute) and discharge start/end.
- 43707: per-period enable bits (0-5 charge, 6-11 discharge).
- Higher slots repeat the pattern.

The inverter evaluates a window **on its start edge**. Writing a window while already inside it does not trigger the charge until the next edge, so to test, move the start time a couple of minutes ahead and wait for the edge.

The V2 ("Grid TOU", 43708+ and 43711+) registers read as zero on this firmware; they are not used here.

### Force charge / discharge (remote control)

- 43135: select, 0 = off, 1 = force charge, 2 = force discharge.
- 43136: charge power. **Ignored by this firmware during a charge**: the inverter charges at a fixed ~60 A regardless of the value written.
- 43282: RC timeout in minutes.

The RC command is **not latched**. The inverter resets the power setpoint after 30-60 s and drops the mode within a couple of minutes unless the registers are refreshed. Any automation using it must re-write the select and the timeout periodically (a keep-alive loop), the same workaround described in solis_modbus issue #352.

### Registers this firmware will not accept

43018 (force charge SoC), 43024 (reserve SoC), 43027 (force-charge power limit) and 43130 (battery charge power limit) revert to their previous values on every write. With 43027 pinned at its minimum the force-charge power budget is effectively zero, so those settings have to come from the inverter front panel.

## Gotchas found the hard way

**Modbus bus saturation.** Adding ~28 entities to a single `modbus_controller` (many scattered holding registers) overloads the request queue on this module. The log fills with:

```
[modbus]: Frame already active for 1 with 2 requests pending, refused
[modbus_controller]: Poll refused by hub for range 0xA802
```

When this happens **writes silently fail**: a control bit reverts to its previous value and it looks like the inverter is ignoring the command. Reducing the number of polled entities and raising `update_interval` from 5 s to 10 s fixed it. If a Modbus write "does not stick", check for `Poll refused` in the log before blaming the device.

Note: read polls for the data block (0x80xx) can still be refused occasionally on this module; the control-register writes are what matter.

**FC6 vs FC16 was a red herring.** While the bus was saturated, control registers looked like they only accepted function code 6 (single write). After de-loading the bus, function code 16 (multiple write) works for those same registers. The fix was the bus load, not the function code.

**ESPHome 2026.9 migration.** `register_count` was removed from `modbus_controller` sensors. Multi-register reads (inverter clock, serial number) now use `value_type: RAW` plus `response_size: <bytes>` for numeric blocks, and `response_size` for text sensors with `raw_encode: HEXBYTES`.

**Inverter RTC drift.** The inverter clock can run hours off. With a wrong clock the daily counters do not reset at midnight and keep the previous day's total until the clock is corrected, which shows up as production before sunrise. The `inverter_clock` sensor syncs the RTC over NTP when it deviates more than 42 s.

## Home Assistant side

The daily energy templates that feed utility meters must not fall back to zero when the stick restarts. A template like

```
state: "{{ states('sensor.X') | float(0) }}"
```

publishes a literal 0 while the source is unavailable, and the utility meter reads that as a new cycle and adds the whole daily total again. Keep the last value instead:

```
state: "{{ states('sensor.X') if is_number(states('sensor.X')) else this.state }}"
```

## Caveats

Unofficial, no warranty. Writing holding registers to an inverter can change how it behaves; verify values against the front panel before trusting them. This firmware is specific to the S5-EH1P6K-L described above.
