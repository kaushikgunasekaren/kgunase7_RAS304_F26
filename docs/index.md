---
title: Welcome
tags:
- datasheet
- linear actuator
- accelerometer
---
<center>
<font size= "6">Kaushik Gunasekaren Datasheet</font><br>
as part of<br>
<font size= "8"> Modular Spider Leg</font><br>
for<br>
<font size= "5"> Team 102 </font><br>

**Submission: October 29, 2026**
</center>

## Introduction

This datasheet documents my individual subsystem board for RAS 304 (Embedded Systems). It walks through how the board was designed: its block diagram, the components chosen and why, the power budget, the schematic and the bill of materials.

### Project Summary

Team 102 is building a **modular robotic spider leg** for robotics hobbyists and students: a leg made from 3D-printed parts and off-the-shelf electronics that users can buy assembled, repair themselves, and wire into their own walking robots. The leg uses a hub-and-spoke design. Preston's hub board runs the leg kinematics and sends commands over ribbon cables to each teammate's board, and each board drives one part of the leg and reports back. Each board has its own power supply; the only connection between teammates' boards is the UART communication link.

My board, **Driver Nano 3**, is the spoke on hub connector 3. In the team's arm sketch it is **PCB-4**: it drives **Motor-2** (an N20 6 V gearmotor) to the joint angle the hub asks for, with rotary potentiometer **P-3** designed for position feedback and motor-current sensing for stall protection. It also reads an **MPU-6050 (GY-521) IMU module** on the arm link to measure jerk and impulse, which it sends back to the hub. More detail on the whole project is in the [Team 102 report](https://ras304-fall26-102.github.io/).

### My Contribution

* Linear actuator control: DRV8833 H-bridge with current limit, MCP601 current-sense amplifier, and closed-loop position from rotary potentiometer P-3. The DRV8833 on my built board failed during bring-up, so an L298N module, wired to the debug-LED nets RD2/RD3, drives the motor until it is replaced. Pot P-3 is not yet coupled to the motor, so the current firmware turns the motor to the commanded angle open loop (drive time × a measured 433 °/s), with SW1 to re-home, and reports the pot's angle on the UART line. The link with the hub was verified on 11 Dec 2026.
* Motion sensing: off-board MPU-6050 (GY-521) module on I2C for acceleration and jerk data (revision 4; it replaced the ADXL345 module, and the on-board ADXL343 footprint is not fitted from revision 2).
* Board power: 9 V input with fuse and reverse-polarity protection, a 6 V motor rail and a 5 V logic rail.
* UART link to the hub over the class-standard 8-pin ribbon cable: the joint angle the hub sends (from its IR remote or inverse kinematics) moves my motor, and my IMU data goes back to the hub ([firmware](07-Microcontroller-Code/Microcontroller-Code.md)).

### Navigating this datasheet

| Section | What you'll find |
|---|---|
| [Block Diagram](01-Block-Diagram/Block-Diagram.md) | Supply domains, every major part and the microcontroller pin each signal uses, and how the design meets the team requirements |
| [Component Selection](02-Component-Selection/Component-Selection.md) | Options compared for each major part, the choice and why, the MCC configuration, and cost |
| [BOM](03-BOM/BOM.md) | Every part on the board with part numbers, reference designators, order quantities and vendors, plus local datasheets |
| [Schematics](04-Schematic/schematic.md) | The full KiCad schematic (image, PDF and project ZIP) and how it meets user needs |
| [Power Budget](05-Power-Budget/Power-Budget.md) | Current on each rail, regulator heat, and what the budget changed in the design |
| [PCB Design](06-PCB-Design/PCB-Design.md) | The KiCad board layout (images, PDF, Gerbers and ECAD zip), as built |
| [Microcontroller Code](07-Microcontroller-Code/Microcontroller-Code.md) | The packaged MPLAB X project and the subsystem verification build |

Team report: [https://ras304-fall26-102.github.io/](https://ras304-fall26-102.github.io/)
