---
title: Schematics
tags:
- schematic
- KiCad
---

# Schematics

**RAS 304 – Individual Datasheet (Kaushik) – Driver Nano 3 (PCB-4): Motor-2 + IMU + Pot P-3**
Project: Team 102 Modular Spider Leg (my board is the spoke on hub connector 3)

**Page link:** [https://kaushikgunasekaren.github.io/kgunase7_RAS304_F26/04-Schematic/schematic/](https://kaushikgunasekaren.github.io/kgunase7_RAS304_F26/04-Schematic/schematic/)

## Overview

This schematic is my individual subsystem board, drawn in KiCad 10. It follows my [Block Diagram](../01-Block-Diagram/Block-Diagram.md), [Component Selection](../02-Component-Selection/Component-Selection.md) and [Power Budget](../05-Power-Budget/Power-Budget.md) pages. The board takes a position command from Preston's hub board over the ribbon cable. It drives Motor-2 (an off-board N20 6 V gearmotor) through a DRV8833 H-bridge, closes the loop with rotary potentiometer P-3 at the joint, and reads an off-board ADXL345 accelerometer module on the arm link for jerk / impulse sensing. Status and IMU data go back to the hub over UART.

* **Power:** a 9–12 V barrel jack feeds a removable 1 A fuse and a 1N5819 reverse-polarity diode. Two through-hole linear regulators share the C1/C2 input capacitors. The **L7805CV (5 V logic rail)** powers the Curiosity Nano and the green power LED. The **LM317TG (6 V motor rail, set to 5.9 V by R17 and R18)** powers only the DRV8833 and the N20 motor, which is rated 6 V. The Nano's on-board regulator (VTG) supplies 3.3 V to the IMU, the op-amp and the potentiometer. Only the motor and its driver run above 5 V; the raw 9–12 V reaches only the two regulator inputs.
* **Controller:** the PIC18F57Q43 Curiosity Nano, drawn as a custom symbol with my initials (KG). It is fed from 5 V through jumper JP1 and Schottky diode D3, so the Nano's USB 5 V cannot back-feed the board's 5 V rail. There are 0.1 µF bypass capacitors on VBUS and VTG.
* **Actuator with driver circuit:** a DRV8833, powered from the 6 V rail through JP2, drives the motor from AIN1/AIN2 (RC2, RD0 PWM), with nSLEEP (RD1) and nFAULT (RB1). The 0.33 Ω sense resistor sets the chopping current limit at about 0.61 A, which stays within the 1 A adapter even in a fault. D6–D9 clamp the motor's back-EMF to VM and GND. JP2 isolates the 6 V motor rail for debugging.
* **Current-sense signal conditioning:** a 159 Hz RC low-pass and an MCP601 non-inverting amplifier with a gain of 11 turn the 0–0.2 V sense voltage into 0–2.2 V for the ADC (RA0). A 1.6 kHz anti-alias filter follows the amplifier.
* **Sensor:** from revision 4 the IMU is an off-board MPU-6050 (GY-521) module on the arm link (revision 2 used an ADXL345 GY-291 module on the same pins), wired over I2C to the spare header J6 (RC0 SDA, RC1 SCL, +3V3, GND), with its optional INT on J5-2 (RB2). The on-board ADXL343BCCZ footprint (U5, SPI1 on RC3/RC4/RC5, CS on RD4, INT1 on RB0) stays on the board but is marked DNP. The 10k rotary potentiometer P-3 (off-board, on J7) is filtered and read on RA1.
* **Team interface:** a 2x4 IDC header with pin 1 = UART RX (RC7) from the hub, pin 2 = UART TX (RC6) to the hub, and pin 8 = GND (signal reference only). Pins 3–7 are broken out on J3. No power passes through the ribbon: every teammate's board has its own supply, and the ribbon carries only the UART link.
* **Debug and expansion:** two debug LEDs (RD2, RD3), a hardware-debounced push button (RD5), 13 bare PCB test pads, and two 13-pin spare GPIO headers that bring out every unused Nano I/O pin.

![Driver Nano 3 subsystem schematic](Subsystem-Schematic-KG.png)
**Figure 1:** Driver Nano 3 subsystem schematic (click to enlarge, or open the PDF below for full resolution).

## Resources

* The updated schematic (revision 4, 10 Dec 2026) as a high-resolution PDF is available [*here*](Subsystem-Schematic-KG.pdf).
* The KiCad project files (schematic, PCB, custom symbol and footprint libraries) are on the [PCB Design](../06-PCB-Design/PCB-Design.md) page, so there is one up-to-date copy.

## Revision 4 (10 Dec 2026)

* **IMU module changed to the MPU-6050 (GY-521).** Only the two IMU text notes on the schematic changed: SDA = RC0 (J6-11), SCL = RC1 (J6-10), VCC = 3V3 (J6-12), GND = J6-13, INT = RB2 (J5-2, optional); AD0, XDA and XCL are left open (I2C address 0x68). No nets, parts or footprints changed, so the PCB is unchanged.
* **Motor driver on the built board.** The DRV8833 (U3) failed during bring-up (its internal VINT and charge-pump rails were dead). Until a new one is fitted, an L298N module drives the motor: IN1 on RD2 and IN2 on RD3, taken from the Nano-side leads of R2 and R3 (RA3/RA4 on J5 gave no output on this board), power from +6 V (TP13) with JP2 removed. This is a bench wiring, not a schematic change. The schematic still shows U3, because a replacement part goes in the same place.
* **Checks after the edit:** ERC 0 errors and 1 warning (the same BISEN / PWR_FLAG warning as before).

## Revision 3, as built (8 Dec 2026)

The schematic and PCB now match the assembled board. The edits are:

* **F1 fuse clips.** The fuse clips used on the board have one pin each, but the clip footprint has two holes per clip, and only one hole of each pair was routed. On the built board a jumper wire connects the routed hole to the hole the clip pin ended up in. On the PCB, both holes of each clip are now joined in top copper (the J1-side pair on VIN_JACK, the D1-side pair on VIN_FUSED), so a clip pin works in either hole. The netlist did not change.
* **R18 = 1 kΩ in parallel with 4.7 kΩ (about 825 Ω)** instead of 820 Ω, which was not in TECH 162 stock. With R17 = 220 Ω the LM317 output is 1.25 × (1 + 825 / 220) ≈ 5.9 V, and 5.9 V was measured at TP13. Both resistors share the R18 footprint.
* **U5 stays DNP.** The off-board GY-291 (ADXL345) wiring is now written on the schematic: SDA = RC0 (J6-11), SCL = RC1 (J6-10), 3V3 = J6-12, GND = J6-13, INT1 = RB2 (J5-2).
* **Checks after the edit:** ERC 0 errors and 1 warning (the expected BISEN / PWR_FLAG warning); PCB DRC 0 violations, 0 unconnected items, 0 schematic-parity issues.

## Revision 2 (23 Nov 2026)

The BOM was redone to match the team's arm sketch (see [BOM, revision 2](../03-BOM/BOM.md#revision-2-changes-2026-11-23)). No nets or footprints changed, so the PCB routing, DRC result and JLCDFM check still stand. The schematic edits are:

* **Title and block labels** now name the board's sketch roles: Motor-2 (DRV8833 to an off-board N20 6 V gearmotor on J4) and joint feedback from 10k rotary pot P-3 (off-board, on J7).
* **U5 (ADXL343BCCZ) marked DNP** on the schematic and PCB. The IMU is now an ADXL345 (GY-291) module on the arm link, connected by a short I2C cable to J6 and J5 (pin table on the [BOM page](../03-BOM/BOM.md#revision-2-changes-2026-11-23)). U5's pads are kept, so the on-board IMU can still be fitted later.
* **Checks after the edit:** ERC still 0 errors and 1 warning (the expected BISEN / PWR_FLAG warning); PCB DRC 0 violations, 0 unconnected items, 0 schematic-parity issues.

## Updates for the PCB (15 Nov 2026)

The circuit is unchanged. These schematic edits were made while laying out the board:

* **Footprints assigned to every part.** The Curiosity Nano (U1) and the PJ-002A barrel jack (J1) now use custom footprints from my footprint library `RAS304_KG.pretty`, named with my initials (KG).
* **Footprint copies for the course design rules.** The pin headers, IDC header, TO-220 regulators, 1N5819 diodes, push button and fuse clips use `_KG` copies of the KiCad footprints with larger pads or standard drill sizes, so every pad meets the 15 mil annular-ring rule and the Peralta drill list. The axial resistors, 5 mm LEDs, radial electrolytics and test pads use `_KG` copies with the silkscreen pulled back from the pads (from the JLCDFM check).
* **DRV8833 footprint.** The DRV8833 now uses the HTSSOP-16 PowerPAD footprint without the 0.3 mm thermal vias, which are smaller than the 0.5 mm minimum hole. The PowerPAD connects to the top ground pour.
* **Test pads on the board.** TP1–TP13 were marked "exclude from board". They are now placed on the PCB and still excluded from the BOM (they are bare pads with no part).
* **ERC:** still 0 errors and 1 warning (the BISEN / PWR_FLAG warning explained below).

## How the Schematic Meets User Needs and Product Requirements

The team's users are robotics hobbyists and students who want a leg they can wire into their own robot, repair and modify (see the team's [Product Requirements](https://ras304-fall26-102.github.io/04-Product-Requirements/)). This board has to move one joint on command and report how the leg is moving, safely and with parts a user can replace. The circuit does that as follows:

* **Moving the joint on command (user need: a leg that "just works" from simple commands).** The hub sends a target position over UART (pin 1 of the ribbon, RC7). The PIC compares it with the P-3 rotary-pot reading on RA1 and drives the DRV8833 with two PWM signals (RC2, RD0). Because the pot gives an absolute joint angle, the joint knows where it is at power-up without a homing move.
* **Motor at its rated voltage.** The LM317TG gives the 6 V motor its full rated voltage, while the L7805CV keeps the Curiosity Nano on a separate, quieter 5 V rail. Motor start-up and stall current cannot pull the microcontroller's supply down and reset it.
* **Stall and fault protection (Req. 6.1).** The 0.33 Ω sense resistor makes the DRV8833 chop the current at about 0.61 A. The MCP601 amplifies the 0–0.2 V sense voltage to 0–2.2 V so the PIC can see a stall clearly on RA0 and stop the motor before it overheats. nFAULT (RB1) reports driver over-current or over-temperature, and D6–D9 clamp back-EMF from the motor.
* **Supply protection (Req. 6.3).** A removable 1 A fuse protects against shorts, the 1N5819 protects against a reversed adapter, and both regulators have internal current limits and thermal shutdown.
* **Safe state when the controller is not running (Req. 6.4).** nSLEEP has a 10k pull-down, so the motor driver is off while the PIC is in reset or being programmed. The ADXL343 chip select has a pull-up, so if U5 is ever fitted it stays idle. Firmware can drop nSLEEP if hub commands stop arriving.
* **Motion sensing for the team (jerk / impulse).** The MPU-6050 (GY-521) module on the arm link is read over I2C (RC0/RC1) at 200 samples per second, with an optional data-ready interrupt on RB2. The PIC computes jerk from each new sample and sends acceleration and jerk back to the hub over UART (RC6).
* **Standard interfaces (Req. 2.2).** UART to the hub over the class-standard 2x4 ribbon header, and I2C to the off-board accelerometer module.
* **Repairable and modifiable (Req. 4.3, 4.4, 5.2).** The motor (J4), pot (J7) and IMU module (J6) plug into headers, the fuse sits in clips, nearly every part is through-hole, and every unused Nano pin is broken out on J5 and J6. JP1 and JP2 let a user isolate the Nano or the motor rail while debugging, and the test pads, debug LEDs and button make bring-up easier.

## Custom symbols

All custom symbols are in `RAS304_KG.kicad_sym` and carry my initials (KG) in the symbol name and body:

| Symbol | Part | Notes |
|---|---|---|
| `PIC18F57Q43_Curiosity_Nano_KG` | Microchip DM164150 Curiosity Nano | 56-pin edge connector, numbered 1–28 down the left and 29–56 up the right |
| `L7805CV_KG` | ST L7805CV | 1 = IN, 2 = GND, 3 = OUT (TO-220) |
| `LM317_KG` | onsemi LM317TG | 1 = ADJ, 2 = OUT, 3 = IN (TO-220) |
| `DRV8833PWPR_KG` | TI DRV8833PWPR | HTSSOP-16 with PowerPAD (pin 17) to GND |
| `ADXL343BCCZ_KG` | Analog Devices ADXL343BCCZ | LGA-14 (3 × 5 mm); RES pin 3 left open, RES pin 11 to GND through R16 |
| `MCP601_KG` | Microchip MCP601-I/P | PDIP-8 (pins 1, 5, 8 not connected) |

## Microcontroller pin assignments

| Function | PIC18F57Q43 pin | Net |
|---|---|---|
| UART1 RX (from hub, ribbon pin 1) | RC7 | UART_RX |
| UART1 TX (to hub, ribbon pin 2) | RC6 | UART_TX |
| PWM to DRV8833 AIN1 / AIN2 | RC2 / RD0 | AIN1 / AIN2 |
| DRV8833 sleep (output) | RD1 | nSLEEP |
| DRV8833 fault (input, 10k pull-up) | RB1 | nFAULT |
| Motor current (ADC, amplified) | RA0 | ISENSE_ADC |
| Joint position, pot P-3 (ADC) | RA1 | POS_ADC |
| Off-board IMU I2C1 SDA / SCL (rev 2, via J6) | RC0 / RC1 | RC0 / RC1 |
| Off-board IMU INT1 (rev 2, via J5-2, optional) | RB2 | RB2 |
| U5 SPI1 SCK / SDI / SDO, chip select (U5 DNP) | RC3 / RC4 / RC5, RD4 | SPI_SCK / SPI_MISO / SPI_MOSI, IMU_CS |
| U5 data-ready interrupt (U5 DNP) | RB0 | IMU_INT1 |
| Debug LEDs | RD2, RD3 | LED_DBG1, LED_DBG2 |
| Debug button (debounced) | RD5 | BTN_DBG |
| Spare GPIO (J5, J6) | RB4, RB2, RA2–RA7, RE0–RE2, RF2–RF7, RB3, RB5, RD6, RD7, RC0, RC1 (RC0, RC1, RB2 now used by the IMU) | same as pin name |

## Part numbers

Every component has a manufacturer part number (also in the `MPN` field of each symbol and in `BOM.csv` inside the ZIP). Off-board parts connect through headers: the N20 motor (lab Pololu #3067 or DORHEA N20 6 V) on J4, the rotary pot P-3 (Comimark WH148 B10K) on J7, and the IMU module on J6/J5 (MPU-6050 GY-521 from revision 4; Hailege ADXL345 GY-291 in revision 2).

| Reference | Value | Manufacturer | Part number | Qty |
|---|---|---|---|---|
| C1 | 0.33uF 50V | KEMET | C320C334K5R5TA | 1 |
| C2 | 47uF 25V | Nichicon | UVR1E470MDD | 1 |
| C3-C7,C10,C12-C16,C18 | 0.1uF 50V | KEMET | C320C104K5R5TA | 12 |
| C8 | 0.01uF 50V | KEMET | C315C103K5R5TA | 1 |
| C9,C17 | 10uF 25V | Nichicon | UVR1E100MDD | 2 |
| C11 | 2.2uF 25V | TDK | FA16X7R1E225KNU06 | 1 |
| D1,D3,D6-D9 | 1N5819 40V 1A | onsemi | 1N5819RLG | 6 |
| D2 | Green WP7113GD | Kingbright | WP7113GD | 1 |
| D4 | Red WP7113ID | Kingbright | WP7113ID | 1 |
| D5 | Yellow WP7113YD | Kingbright | WP7113YD | 1 |
| F1 | 1A Fast 0217001.HXP | Littelfuse | 0217001.HXP + 2x Keystone 3517 clips | 1 |
| J1 | PJ-002A | Same Sky (CUI Devices) | PJ-002A | 1 |
| J2 | Molex 0702460801 | Molex | 0702460801 | 1 |
| J3 | 1x05 header | Sullins | PREC040SAAN-RC (cut from 40-pin strip) | 1 |
| J4 | 1x02 motor header | Sullins | PREC040SAAN-RC (cut from 40-pin strip) | 1 |
| J5,J6 | 1x13 header | Sullins | PREC040SAAN-RC (cut from 40-pin strip) | 2 |
| J7 | 1x03 pot header | Sullins | PREC040SAAN-RC (cut from 40-pin strip) | 1 |
| JP1 | VBUS isolate | Sullins | PREC040SAAN-RC (cut from strip) + QPC02SXGN-RC shunt | 1 |
| JP2 | Motor isolate | Sullins | PREC040SAAN-RC (cut from strip) + QPC02SXGN-RC shunt | 1 |
| R1,R5,R13,R14 | 1k 1/4W | Stackpole | CF14JT1K00 | 4 |
| R2,R3 | 330R 1/4W | Stackpole | CF14JT330R | 2 |
| R4,R6,R7,R9,R10,R15,R16 | 10k 1/4W | Stackpole | CF14JT10K0 | 7 |
| R8 | 0.33R 1W 5% | YAGEO | FMP100JR-52-0R33 | 1 |
| R11 | 47k 1/4W | Stackpole | CF14JT47K0 | 1 |
| R12 | 4.7k 1/4W | Stackpole | CF14JT4K70 | 1 |
| R17 | 220R 1/4W | Stackpole | CF14JT220R | 1 |
| R18 | 825R (1k ∥ 4.7k) 1/4W, rev 3 | Stackpole | CF14JT1K00 + CF14JT4K70 | 2 |
| SW1 | 1825910-6 | TE Connectivity | 1825910-6 | 1 |
| U1 | PIC18F57Q43 Curiosity Nano | Microchip | DM164150 (on 2x Sullins PPTC281LFBN-RC) | 1 |
| U2 | L7805CV | STMicroelectronics | L7805CV | 1 |
| U3 | DRV8833PWPR | Texas Instruments | DRV8833PWPR | 1 |
| U4 | MCP601-I/P | Microchip | MCP601-I/P | 1 |
| U5 | ADXL343BCCZ (DNP, rev 2) | Analog Devices | ADXL343BCCZ | 0 |
| U6 | LM317TG | onsemi | LM317TG | 1 |
| TP1–TP13 | Test pads | – | Bare PCB pads (no part, $0) | 13 |

## Budget choices

The team budget is $70–80 for four boards (about $17.50–20.00 per board; see [Component Selection](../02-Component-Selection/Component-Selection.md)). The schematic keeps costs down where it can:

* **Test points:** bare PCB pads cost nothing, instead of about $0.35 each for purchased test points.
* **Headers and jumpers:** all are cut from one 40-pin break-away strip.
* **Heatsink:** the L7805CV now carries only the Nano and the LED (about 0.1 A), so it needs no heatsink. Only the LM317TG, which carries the motor current, gets a small TO-220 heatsink: at the stall-current design point it runs close to its 125 °C limit without one, and a 12 V adapter makes a heatsink necessary (see the [Power Budget](../05-Power-Budget/Power-Budget.md)).

New items compared with Component Selection: the 6 V regulator, the MCP601-I/P, the 0.33 Ω 1 W sense resistor and six 1N5819 diodes, about $4–5 in total. Passives and headers should come from lab stock where possible, and the full part list is on the [BOM](../03-BOM/BOM.md) page.

## Design checks

* **ERC:** KiCad ERC passes with 0 errors and 1 warning. The warning is the DRV8833's unused bridge-B sense pin (BISEN, bidirectional) tied to GND, where the GND PWR_FLAG sits; this is expected.
* **Capacitor voltage margin (at least 25%):** 50 V ceramics on every rail; 47 µF / 25 V on 9–12 V; 10 µF / 25 V electrolytics and the 2.2 µF / 25 V VINT ceramic on 5 V and lower.
* **Test pads:** TP1–TP13 are bare PCB pads, so they are not in the BOM.
* **Through-hole parts:** every component is through-hole except the DRV8833PWPR (HTSSOP-16) and the ADXL343BCCZ (LGA-14, now DNP). Neither comes in a through-hole package; both were accepted on my Component Selection page.
* **Resistor power margin (at least 50%):** sense resistor 0.61² × 0.33 = 0.12 W, rated 1 W. All other resistors dissipate less than 10 mW and are rated 1/4 W.
* **Unused inputs:** DRV8833 BIN1/BIN2 are pulled down through 10k, and the ADXL343 reserved pin 11 goes to GND through R16 (10k). ADXL343 CS has a 10k pull-up and DRV8833 nSLEEP a 10k pull-down, so both stay in a safe state while the MCU is in reset.

## Open items

1. Done for the PCB: the Curiosity Nano and PJ-002A footprints were made (see [PCB Design](../06-PCB-Design/PCB-Design.md)). The Nano's 0.6 in row spacing matches Microchip's 56-pin Curiosity Nano board-outline drawing; a final fit check on a 1:1 printout is still planned.
2. Breadboard the DRV8833 current-sense amplifier and confirm the gain and the stall threshold with the real motor.
3. Fit the LM317TG heatsink, and check its temperature once the board runs; with a 12 V adapter it is required (see the [Power Budget](../05-Power-Budget/Power-Budget.md)).
