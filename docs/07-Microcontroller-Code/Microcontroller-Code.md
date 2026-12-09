---
title: Microcontroller Code
tags:
- Firmware
- PIC18F57Q43
- MPLAB X
---

# Microcontroller Code

**RAS 304 – Individual Datasheet (Kaushik) – Driver Nano 3 (PCB-4): Motor-2 + IMU + Pot P-3**
Project: Team 102 Modular Spider Leg (my board is the spoke on hub connector 3)

**Page link:** [https://kaushikgunasekaren.github.io/kgunase7_RAS304_F26/07-Microcontroller-Code/Microcontroller-Code/](https://kaushikgunasekaren.github.io/kgunase7_RAS304_F26/07-Microcontroller-Code/Microcontroller-Code/)

## Download

* **MPLAB X project (packaged):** [RAS_304_Final.X.zip](RAS_304_Final.X.zip). It holds `newmain.c`, the MCC configuration (`RAS_304_Final.mc3`), the Makefile and `nbproject/`. To build it, unzip the project, open `RAS_304_Final.X` in MPLAB X with XC8 and program the PIC18F57Q43 Curiosity Nano over USB.

## What the code does

* **MCU:** PIC18F57Q43 Curiosity Nano, XC8, HFINTOSC at 64 MHz. The Nano's target voltage is set to 3.3 V.
* **Motor-2:** N20 6 V gearmotor driven by the DRV8833 (AIN1 = RC2, AIN2 = RD0 on PWM1, nSLEEP = RD1, nFAULT = RB1).
* **Position:** rotary pot P-3 read on RA1 (ADC). Motor current (0.33 Ω sense resistor, MCP601 gain 11) is read on RA0 (ADC).
* **IMU:** ADXL345 (GY-291) over I²C on RC0 = SDA and RC1 = SCL (address 0x53), with INT1 on RB2.
* **Hub link:** UART1 (RX = RC7, TX = RC6, 115200 8N1) on the 8-pin team ribbon J2. Pin 8 of J2 is GND.
* **Software modules:** TIME (Timer0 ms clock), UART/COMMS, MOTION (PWM, ADC and position control), SENSING (IMU) and the main loop.

### UART commands (hub → board)

| Command | Action |
|---|---|
| `M<deg>` | Move the joint to an angle in degrees (for example `M90`, `M-10`) |
| `S` | Stop: driver off, safe state |
| `E` | Clear a fault and return to IDLE |
| `Q` | Send a status line now |
| `C` | Calibration dump: raw position ADC, raw current ADC, current offset |

The board answers each command with `OK` or `ERR,<reason>` and sends a status line
`D,<angle_x10>,<target_x10>,<state>,<motor_mA>,<peak_jerk>,<impulse>,<peak_mg>,<imu_ok>` on a fixed period.
If no valid command arrives within the comm-loss timeout (1 s by default), the driver is put to sleep until the next `M` command.

## Verification build (bidirectional motor test)

The test set for my subsystem is the **bidirectional motor**: run one direction, run the opposite direction, and change direction when a pin changes state (pushbutton SW1).

The DRV8833 (U3) on my board failed during bring-up. Its internal VINT (pin 14) and charge-pump (VCP, pin 11) rails were dead, even though VM, nSLEEP and GND were correct. Until a new DRV8833PWPR is fitted, the motor test uses an L298N module as a bench stand-in. The packaged project is set to that bench build:

| Flag | Value | Meaning |
|---|---|---|
| `BENCH_TEST` | 1 | Bench test mode |
| `EXT_DRIVER_ON_J5` | 1 | Drive an external driver instead of U3 |
| `BENCH_GPIO_ONLY` | 1 | Plain on/off drive, no PWM |
| `BENCH_DIR_ON_LEDS` | 1 | IN1 = RD2 (red LED net), IN2 = RD3 (yellow LED net) |
| `BENCH_MODE_CYCLE` | 1 | SW1 cycles FORWARD → REVERSE → POT mode |

* **Forward:** red LED D4 on, motor turns one way.
* **Reverse:** yellow LED D5 on, motor turns the other way.
* **Pot mode:** pot above mid-travel = forward, below = reverse, middle = stopped.
* Each SW1 press (RD5, idles high through R4) moves to the next mode, which reverses the motor on a pin-state change.

To return to the full firmware once U3 is replaced, set `BENCH_TEST`, `EXT_DRIVER_ON_J5`, `BENCH_GPIO_ONLY`, `BENCH_DIR_ON_LEDS` and `BENCH_MODE_CYCLE` to 0, and set `BENCH_CHECK_NFAULT` and `BENCH_CHECK_STALL` back to 1.

## Power and pin checks

Measured on the board against GND (TP4/TP5): +9 V (TP1) ≈ 9.1 V, +5 V (TP2) ≈ 5.0 V, +6 V (TP13) ≈ 5.9 V and +3V3 (TP3) = 3.3 V.
The +6 V rail uses R18 = 1 kΩ ∥ 4.7 kΩ (≈ 825 Ω) with R17 = 220 Ω, which gives 1.25 × (1 + 825/220) ≈ 5.9 V.
The schematic and PCB pages show these changes in the as-built rev 3 design.

## Related pages

* [Schematic](../04-Schematic/schematic.md)
* [PCB Design](../06-PCB-Design/PCB-Design.md)
