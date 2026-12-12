---
title: Hardware V2.0
tags:
- Hardware
- Lessons
---

# Hardware V2.0

This page lists what I would change in a second revision of my board, PCB-4 (Driver Nano 3: Motor-2, IMU and pot P-3), and why. Every item comes from building, bringing up and testing the first revision. Reference designators are the ones on the [schematic](../04-Schematic/schematic.md) and the [PCB layout](../06-PCB-Design/PCB-Design.md).

![Driver Nano 3 subsystem schematic](../04-Schematic/Subsystem-Schematic-KG.png)

*Figure: the version 1 schematic that the changes below refer to.*

## The built board

![The assembled board, component side](Built-Board-Top-KG.jpg)

*Figure: the assembled board (revision 3 Gerbers) with the PIC18F57Q43 Curiosity Nano fitted, during bring-up and testing.*

![The assembled board, solder side](Built-Board-Bottom-KG.jpg)

*Figure: the solder side of the same board, hand-soldered.*

## Changes to the schematic and PCB

1. **Fuse F1 footprint.** The Keystone 3517 fuse clips have only two pins in total, and on the board the D1-side pin landed in a hole that was not on the D1 net, so a jumper wire now bridges the fuse pad to the D1 net. Version 2 needs a footprint drawn from the clip's own datasheet (pin pitch and which pins are connected checked against the part), or a through-hole fuse holder or a PTC fuse with a standard two-pad footprint. This is the only fault on the board that needed a wire to fix, so it comes first.

2. **R18 value on the LM317 (U6).** The 820 Ω adjust resistor was not stocked in the lab, so R18 was built from 1 kΩ in parallel with 4.7 kΩ (about 825 Ω), which gives about 5.9 V at TP13. Version 2 keeps R17 = 220 Ω and changes R18 to a value the lab stocks, or uses a fixed 6 V regulator, so the +6 V motor rail can be built without a parallel pair.

3. **Motor driver U3 (DRV8833) package and layout.** U3 failed during bring-up: after rework its internal VINT (pin 14) and charge-pump VCP (pin 11) supplies were dead, and solder bridges were found between pins 13/14 (GND/VINT) and 15/16 (AIN2/AIN1). The 0.65 mm pitch HTSSOP with its thermal pad is hard to hand-solder without a stencil. Version 2 would either use a driver in a larger package (for example a SOIC or a through-hole driver module socket), or keep the DRV8833 and add a solder-mask web between the pins, a stencil, and test points on VINT, VCP and nFAULT so a dead chip can be found with a meter in one step. An unpopulated footprint for an external driver header (IN1, IN2, +6 V, GND) would let a module like the L298N plug in cleanly instead of being wired to the LED resistor leads, as was done for the demo.

4. **Driver outputs on J5.** RA3 and RA4 showed no output on header J5 in testing, so the external-driver inputs were taken from the Nano-side leads of R2 and R3 (RD2 and RD3) instead. Version 2 would route the motor-driver signals to their own labelled header with test points, and check the J5 traces and the Nano header pins for RA3/RA4 at bare-board inspection.

5. **Hub UART input protection (J2).** The receive line (UART_RX: J2-1, TP6, Nano RC7) is a bare wire on version 1. With the ribbon unplugged it floated and produced stray bytes, which the firmware now handles with RC7's weak pull-up. In the final system the signal passes through two teammates' boards in a daisy chain, and bytes went missing until the chain was reseated. Version 2 would add a 10 kΩ pull-up resistor and a 100&ndash;330 Ω series resistor on UART_RX, a matching series resistor on UART_TX, and a keyed (shrouded) ribbon header so the cable can only be inserted one way.

6. **IMU on the board.** The GY-521 (MPU-6050) module is mounted off the board and wired to J6 and J5 with loose jumper wires (SDA RC0, SCL RC1, 3V3, GND, INT RB2). Version 2 would add a 4- or 5-pin keyed connector, or place the MPU-6050 footprint on the board with its I²C pull-ups, so the IMU cannot be wired wrong and the wires cannot pull loose while the leg moves.

7. **Power path from JP1 and USB.** JP1 powers the Nano from the +5 V rail through D3, and the shunt has to be removed whenever USB is connected for programming or monitoring. This was easy to forget during bring-up. Version 2 would use an ideal-diode or power-mux part so the board and USB can be connected at the same time.

8. **Pot P-3 connector and mounting.** The pot is wired to J7 and has to be mechanically coupled to the joint for closed-loop control. Version 2 would put a locking 3-pin connector on J7 and a mounting hole pattern for the pot, so the pot stays coupled to the shaft and its wires do not strain the solder joints.

9. **Current sense with any driver.** The 0.33 Ω sense resistor and MCP601 amplifier (U4) only see the DRV8833's current. With the external L298N the motor current bypasses them, so the firmware has no stall detection except a move timeout. Version 2 would place the sense resistor in the motor's ground return on the board, so stall detection works with either driver.

10. **Test points and labels.** The test points (TP1&ndash;TP13) made bring-up much faster. Version 2 would add test points on VINT, VCP, nFAULT and the IMU I²C lines, print the expected voltage beside each rail test point, and add a GND hook point near the motor connector.

## What worked and stays the same

* The power chain (9 V jack, F1, D1, L7805 to +5 V, LM317 to +6 V) measured within spec: TP1 about 9.1 V, TP2 about 5.0 V, TP13 about 5.9 V.
* The Curiosity Nano socket, the SW1 button with its pull-up, the two debug LEDs and the pot input filter (R14 with C15) worked as designed.
* The 8-pin team ribbon pinout (UART RX on pin 1, TX on pin 2, GND on pin 8) passed loopback tests through J2 and the cable, and carried the main Nano's angle bytes in the final system test.
