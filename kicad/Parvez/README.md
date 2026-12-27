# Micromouse Starter Kit

KiCad hardware design for the Robotics Club Micromouse starter kit. The board uses an ESP32-DEVKITM-1, four IR sensing channels, an MPU6050 IMU carrier, and a TB6612FNG motor driver carrier with connectors for motor encoders.

## Open the project

1. Open [`Starter_Kit.kicad_pro`](Design/Starter_Kit.kicad_pro) in KiCad 10 with the standard KiCad symbol and footprint libraries installed.
2. Open [`Starter_Kit.kicad_sch`](Design/Starter_Kit.kicad_sch) to view the full schematic or [`Starter_Kit.kicad_pcb`](Design/Starter_Kit.kicad_pcb) to view the board layout.

The project library tables load the custom symbols and footprints from [`Libraries/`](Libraries/) using project-relative paths. [KiCad PCB Editor documentation](https://docs.kicad.org/10.0/en/pcbnew/pcbnew.html)

## Schematic sheets

| File | Circuit |
| --- | --- |
| [`MCU.kicad_sch`](Design/MCU.kicad_sch) | ESP32 controller, switches, and status LEDs |
| [`Sensors.kicad_sch`](Design/Sensors.kicad_sch) | Four IR sensing channels |
| [`IMU.kicad_sch`](Design/IMU.kicad_sch) | MPU6050 IMU carrier |
| [`peripherals.kicad_sch`](Design/peripherals.kicad_sch) | Motor driver and encoder connectors |
| [`reg.kicad_sch`](Design/reg.kicad_sch) | Voltage regulator and input protection |

## Fabrication and mechanical references

[`Fabrication/`](Fabrication/) contains the existing Gerbers, drill files, Gerber ZIP, BOM, and component placement CSV. [`Design/Models/`](Design/Models/) contains reference STEP exports.

The current PCB contains component placement and a board outline. Routing is still pending.
