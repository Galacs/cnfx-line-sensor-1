# CNFX Line Sensor 1

*2026-11-24 - 2026-11-27*

Line sensor for the cnfx series with ten reflective sensors, 40mA LED illumination, CAN interface and 5V 1A input efuse.

Documentation: [Valrobotik Docs](https://docs.valrobotik.fr/sdl/architecture/cnfx-line-sensor-1)

## IC List

- STM32F103C8Tx (Main MCU)
- AP7361C-33FGE (3V3 LDO)
- SN65HVD230 (CAN transceiver)
- TPS259472A (5A input eFuse)
- 10x QRE1113GR (reflectance sensor)
- AP3031 (LED driver)

## Related repositories

- [Valrobotik/cnfx-line-sensor-lib](https://github.com/Valrobotik/cnfx-line-sensor-lib) (CNFX line sensor firmware/library)

## Top preview

![Board top preview](docs/preview_top.png)

## Preview 3d render

![Board 3D preview](docs/preview_iso.png)

![Board bottom preview](docs/preview_bottom.png)
