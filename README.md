# hot-chamber

A Kiln OS plugin for the Flashforge AD5X that adds an actively heated chamber
on a second MCU (EBB42, STM32G0B1): a chamber heater driven by an air
temperature sensor, and a cooling fan that protects the heater element.

## What it provides

- **Chamber heater** — `[heater_generic chamber]` on `EBB42:PB13`.
- **Air temperature sensor** — PT1000 via MAX31865 on `EBB42:PA4` (RTD, 2-wire),
  used as the heater's feedback sensor.
- **Heater cooling fan** — `[temperature_fan heater_cooling_fan]` on
  `EBB42:PA0`, driven by an NTC 3950 sensor on `EBB42:PA3` (the element's own
  temperature). The fan keeps running after the heater is switched off until
  the element cools below `target_temp` (40 °C).
- **Heater verification** — `[verify_heater chamber]` with relaxed limits
  tuned for a slow chamber warm-up.

## Hardware

A second MCU **EBB42 (STM32G0B1)** is required.

- **Connection:** the EBB is connected to the **J28 USB** port of the AD5X
  (see the Kiln OS pinout:
  https://github.com/kilnos-labs/kiln-os/blob/main/docs/pinout-ad5x.md).
- **Firmware:** the EBB runs the **USB** firmware (communication over USB,
  **not CAN**).
- **More about the board:** https://github.com/bigtreetech/EBB

The `[mcu EBB42]` section is declared by this plugin so it works standalone.
If another plugin (e.g. `power-off-button`) declares the same MCU, Klipper
merges the sections and prints a warning — this is not an error.

| Function | Pin |
|---|---|
| Chamber heater | `EBB42:PB13` |
| Air sensor (MAX31865, PT1000, 2-wire) | `EBB42:PA4` |
| Cooling fan | `EBB42:PA0` |
| Fan sensor (NTC 3950) | `EBB42:PA3` |

## Files

```
plugin.json   the plugin manifest
plugin.cfg    the Klipper configuration (MCU, heater, sensor, fan, verify)
```

## 3D models

The `3d models` folder contains the 3D files for the parts:

- `stl/` — STL files for 3D printing.
- `sld/` — SolidWorks 3D model files.

## Requirements

- Kiln OS with plugin support (`requires_os`).
- A second EBB42 MCU wired as above.

## Licence

GPL-3.0, as Kiln OS.
