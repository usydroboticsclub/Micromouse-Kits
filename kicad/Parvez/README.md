# Micromouse Starter Kit

KiCad hardware design for the Robotics Club Micromouse starter kit. The board uses an ESP32-DEVKITM-1, four IR sensing channels, an MPU6050 IMU carrier, and a TB6612FNG motor driver carrier with connectors for motor encoders.

## Open the project

1. Open [`Starter_Kit.kicad_pro`](Starter_Kit.kicad_pro) in KiCad 10 with the standard KiCad symbol and footprint libraries installed.
2. Open [`Starter_Kit.kicad_sch`](Starter_Kit.kicad_sch) to view the full schematic or [`Starter_Kit.kicad_pcb`](Starter_Kit.kicad_pcb) to view the board layout.

The project library tables load the custom symbols and footprints from [`Libraries/`](Libraries/) using project-relative paths. [KiCad PCB Editor documentation](https://docs.kicad.org/10.0/en/pcbnew/pcbnew.html)

## Schematic sheets

| File | Circuit |
| --- | --- |
| [`MCU.kicad_sch`](MCU.kicad_sch) | ESP32 controller, switches, and status LEDs |
| [`Sensors.kicad_sch`](Sensors.kicad_sch) | Four IR sensing channels |
| [`IMU.kicad_sch`](IMU.kicad_sch) | MPU6050 IMU carrier |
| [`peripherals.kicad_sch`](peripherals.kicad_sch) | Motor driver and encoder connectors |
| [`reg.kicad_sch`](reg.kicad_sch) | Voltage regulator and input protection |

[`drafts/`](drafts/) contains the standalone test-point and IR sensor schematics. [`models/`](models/) contains two dated STEP exports from earlier board revisions.

The current PCB contains component placement and a board outline. Routing is still pending, and the STEP exports are reference models.
