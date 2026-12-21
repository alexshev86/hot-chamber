# hot-chamber

A Kiln OS plugin for the Flashforge AD5X that adds an actively heated chamber
on a second MCU (EBB42, STM32G0B1): a chamber heater driven by an air
temperature sensor, and a cooling fan that protects the heater element.

## ⚠️ Important: power budget

The AD5X uses a **150 W power supply**. The chamber heater and the nozzle
heater must **not heat up at the same time from cold**: the combined inrush
would trip the PSU (overpower / undervoltage shutdown). Holding a temperature
needs far less power than the initial warm-up, so the safe workflow is to warm
the chamber first, then print, then re-enable the chamber:

1. Turn the chamber heater on and set the chamber temperature you want.
2. Wait until the chamber reaches that temperature.
3. Turn the chamber heater **off**.
4. Start the print job.
5. Wait for the start G-code to finish (the nozzle has reached its printing
   temperature).
6. Turn the chamber heater back on at your target temperature.

After the initial warm-up the chamber only needs a fraction of the power to
**hold** the temperature, so running it together with the nozzle heater during
printing is fine.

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

## Hardware files (3D models, BOM, docs)

The 3D models, the bill of materials and the assembly and wiring
documentation live in a separate repository, so they are not cloned onto the
printer with the plugin:

**https://github.com/alexshev86/hot-chamber-hardware**

- `3d models/stl/` — STL files for 3D printing.
- `3d models/sld/` — SolidWorks 3D model files.
- `BOM.md` — bill of materials.
- `docs/` — assembly and wiring documentation.

## Requirements

- Kiln OS with plugin support (`requires_os`).
- A second EBB42 MCU wired as above.

## Licence

GPL-3.0, as Kiln OS.
