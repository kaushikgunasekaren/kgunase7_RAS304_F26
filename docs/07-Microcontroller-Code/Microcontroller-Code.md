---
title: Microcontroller Code
tags:
- Firmware
- PIC18F57Q43
- MPLAB X
---

# Microcontroller Code

**RAS 304 – Individual Datasheet (Kaushik) – Driver Nano 3 (PCB-4): Motor-2 + IMU**
Project: Team 102 Modular Spider Leg (my board is the spoke on hub connector 3)

**Page link:** [https://kaushikgunasekaren.github.io/kgunase7_RAS304_F26/07-Microcontroller-Code/Microcontroller-Code/](https://kaushikgunasekaren.github.io/kgunase7_RAS304_F26/07-Microcontroller-Code/Microcontroller-Code/)

## Download

* **MPLAB X project (packaged):** [RAS_304_Final.X.zip](RAS_304_Final.X.zip). It holds `newmain.c`, the MCC configuration (`RAS_304_Final.mc3`), the Makefile and `nbproject/`. To build it, unzip the project, open `RAS_304_Final.X` in MPLAB X with XC8 and program the PIC18F57Q43 Curiosity Nano over USB.

## What the code does

* **MCU:** PIC18F57Q43 Curiosity Nano, XC8, HFINTOSC at 64 MHz. The Nano's target voltage is set to 3.3 V.
* **Motor-2:** N20 6 V gearmotor. The on-board DRV8833 (U3) failed during bring-up, so the default build drives an **L298N module** with plain on/off signals: IN1 = RD2 and IN2 = RD3, taken from the Nano-side leads of R2 and R3 (the red and yellow LED nets). RA3/RA4 on header J5 gave no output on my board, so they are not used. The L298N is powered from the +6 V rail (TP13) with JP2 removed, its logic from +5 V (TP2), with its 5V-EN jumper off. Setting `EXT_DRIVER_ON_J5`, `BENCH_GPIO_ONLY` and `BENCH_DIR_ON_LEDS` to 0 switches back to the DRV8833 (AIN1 = RC2, AIN2 = RD0 on PWM1, nSLEEP = RD1, nFAULT = RB1) once U3 is replaced.
* **Position:** pot P-3 (WH148 B10K on J7, read on RA1) is **coupled to the motor**, so the build runs **closed loop** (`POS_SENSOR` = 1): the motor drives until the pot reads the commanded angle. The pot reads rail to rail (raw 0&ndash;4095 ≈ 0&ndash;270°), and its angle is also sent as the last field of the IMU line (`POT_REPORT` = 1). Setting `POS_SENSOR` to 0 falls back to an open-loop estimate (drive time × a measured 433 °/s, `MOTOR_DEG_PER_S`). Motor current (0.33 Ω sense resistor, MCP601 gain 11) is read on RA0 (ADC).
* **IMU:** MPU-6050 (GY-521 module) over I²C on RC0 = SDA (J6-11) and RC1 = SCL (J6-10), address 0x68, powered from +3V3 (J6-12) and GND (J6-13). Its INT pin can go to RB2 (J5-2), but the default build polls the sensor every 5 ms instead.
* **Hub link:** UART1 (RX = RC7 on J2-1, TX = RC6 on J2-2, **9600 8N1**) on the 8-pin team ribbon J2. Pin 8 of J2 is GND. RC7 has its weak pull-up on, so an unplugged ribbon idles high instead of floating, and bytes with a framing error are dropped.
* **Software modules:** TIME (Timer0 ms clock), UART/COMMS (interrupt-free receive ring and non-blocking transmit ring), MOTION (PWM, ADC and position control), SENSING (IMU) and the main loop.

## System verification build (current)

For team System Verification, the main Nano (Preston) sends a joint angle for my joint and my board turns the N20 to that angle in degrees. My board also sends its IMU data and pot angle on the return line; the main Nano's code does not read that line, so it goes onto an unused input.

```mermaid
flowchart LR
    A["Main Nano (Preston)<br/>via Akshan's and Bexx's boards"] -- "J2-1: 1 byte = angle in degrees<br/>9600 8N1" --> B["Driver Nano 3<br/>UART1 RX (RC7)"]
    B --> C["Target angle<br/>(degrees)"]
    C --> D["Closed-loop control<br/>error = target - pot angle"]
    D --> E["L298N (IN1 = RD2, IN2 = RD3)<br/>N20 motor"]
    E -- "shaft turns pot" --> P
    P -- "angle, 0-4095 = 0-270 deg" --> D
    D -- "pot within 3 deg" --> F["Stop and hold"]
    S["SW1 (RD5)"] -- "clear fault" --> D
    G["MPU-6050 IMU (GY-521)<br/>I2C, 200 Hz"] --> H["Acceleration, jerk<br/>and pot angle"]
    P["Pot P-3 (RA1)<br/>coupled to motor"] --> H
    H -- "J2-2: I,ax,ay,az,jerk,ok,pot<br/>20 Hz (not read by the main Nano)" --> A
```

*Figure: Driver Nano 3 data flow in the system verification build.*

### Main Nano → Driver Nano 3 (J2-1)

The format and baud rate are the ones in the main Nano's code. It sends one raw byte per joint with `UARTn_Write((uint8_t)angle)`, with no framing, once each time a new set of angles is entered. The byte is the joint angle the main Nano gets from the IR remote (joint mode) or from its inverse kinematics (world-frame mode), in whole degrees (0&ndash;255), and my board turns the shaft until pot P-3 reads that angle.

The signal reaches my J2 through the team's daisy chain: Preston's main Nano → Akshan's board (which also reads it) → Bexx's board (straight pass-through) → my board.

* The target is clamped to the joint's usable range (5° inside each end, 5&ndash;265°) so the pot never runs into its end stops, and the motor drives until the pot reads within ±3° of the target. With `POS_SENSOR` = 0 the angle is instead estimated from drive time × `MOTOR_DEG_PER_S`, 0° is the power-up position and SW1 re-homes.
* Only the newest byte is used when several arrive together, and the board holds the last target until a new byte arrives.
* A negative angle on the main Nano does not survive the `(uint8_t)` cast, so it arrives as a large value (−10 arrives as 246) and the motor turns there.
* The main Nano's code writes joint 1 to UART1, joint 2 to UART2 and joint 3 to UART3, so my angle must be entered in the position of the joint whose UART drives my ribbon. The link was verified on 11 Dec 2026 with a direct ribbon (see [Test results](#test-results-11-dec-2026)).
* The baud rate is not in the main Nano's C code; it is set in its MCC UART configuration, where the default is 9600. My board uses 9600 8N1 (`UART_BAUD`).

Setting `RAW_IS_DEGREES` to 0 maps the byte 0&ndash;255 linearly across the usable range instead.

### Driver Nano 3 → Main Nano (J2-2)

One ASCII line every 50 ms (20 Hz):

```
I,<ax_mg>,<ay_mg>,<az_mg>,<peak_jerk_mgps>,<imu_ok>,<pot_deg>\n
```

| Field | Unit | Meaning |
|---|---|---|
| `ax`, `ay`, `az` | mg (1 mg = 9.81 mm/s²) | Latest MPU-6050 sample, ±8 g range (4096 counts per g, about 0.24 mg per count) |
| `peak_jerk` | mg/s | Largest \|Δa\|/Δt since the previous line |
| `imu_ok` | 0 / 1 | 0 if the IMU did not answer on I²C (it is retried every 500 ms) |
| `pot_deg` | degrees | Pot P-3 angle, whole degrees, 0&ndash;270 (only with `POT_REPORT` = 1; the pot does not drive the motor) |

Example: `I,12,-35,1004,2340,1,149`. A line is about 32 characters, so 20 Hz uses about 67 % of the 9600 baud link. The main Nano's code does not read this line; it is kept for the team's later use and for bench testing. Lines go through a transmit buffer, so sending never delays the 2 ms motor loop.

### Indicators and debug button

| Indicator | Meaning |
|---|---|
| Red LED (RD2) | Motor driving forward (it shares the net with L298N IN1) |
| Yellow LED (RD3) | Motor driving in reverse (L298N IN2) |
| `imu_ok` field in the `I,...` line | 0 = IMU not detected |
| SW1 (RD5) | Clears a latched motor fault (in the open-loop build it also re-homes the angle to 0°) |

With the DRV8833 build (`BENCH_DIR_ON_LEDS` = 0) the LEDs instead show: red flash on every received byte, yellow steady for a latched motor fault and slow blink for a missing IMU.

With the L298N the motor current does not pass the board's sense resistor, so the stall check is turned off. In its place, a move that has not reached the target within 3 s (`MOVE_TIMEOUT_MS`) stops the motor with a stall fault; this also catches a motor wired to turn the pot the wrong way. A pot reading at either rail (a broken wiper or wire) stops the motor with a pot fault. A stall clears itself when a new byte arrives at least 2 s later. The L298N build counts ±3° as on target (±1.5° with PWM). In the open-loop build the motor stops when the estimate is within ±1.5° (`OPEN_TOL_MDEG`).

### Build settings

| Flag | Value | Meaning |
|---|---|---|
| `BENCH_TEST` | 0 | Full firmware |
| `UART_BAUD` | 9600 | Must match the main Nano |
| `RX_RAW_BYTE` | 1 | Raw byte protocol above (0 = the ASCII commands below) |
| `RAW_IS_DEGREES` | 1 | Byte = joint angle in whole degrees (main Nano format) |
| `COMM_TIMEOUT_MS` | 0 | Hold the last target; no comm-loss stop |
| `EXT_DRIVER_ON_J5` | 1 | External L298N instead of U3 (0 = on-board DRV8833 once U3 is replaced) |
| `BENCH_GPIO_ONLY` | 1 | Plain on/off drive, no PWM |
| `BENCH_DIR_ON_LEDS` | 1 | IN1 = RD2, IN2 = RD3 (the LED nets); the LEDs show direction |
| `POS_SENSOR` | 1 | Closed loop on pot P-3 (0 = open-loop estimate) |
| `MOTOR_DEG_PER_S` | 433 | Open-loop build only: shaft speed used for the estimate (measured, see Test results) |
| `POT_REPORT` | 1 | Append the pot P-3 angle to the `I,...` line (0 = pot not read) |
| `MOVE_TIMEOUT_MS` | 3000 | Closed loop only: stop with a stall fault if the target is not reached in time (the only stall protection with the L298N) |
| `HUB_ON_CDC` | 0 | Test only: hub link on the Nano's USB virtual COM port (RF0/RF1), so a PC can play the main Nano |
| `MONITOR_ON_CDC` | 1 | Demo build (the one verified with the main Nano): hub link stays on J2, and every received byte (`R,<byte>`, or `X,<byte>` for a framing error) plus a status line `T,<angle_x10>,<target_x10>,<state>,<duty>` is copied to the Nano's USB port, so the link can be watched on a PC during the demo |
| `IMU_USE_INT_PIN` | 0 | Poll the MPU-6050 every 5 ms (1 = wait for its latched INT on RB2) |

### IMU wiring (GY-521)

| GY-521 pin | Board header | Nano pin |
|---|---|---|
| VCC | J6-12 | +3V3 |
| GND | J6-13 | GND |
| SDA | J6-11 | RC0 |
| SCL | J6-10 | RC1 |
| INT (optional) | J5-2 | RB2 |
| AD0, XDA, XCL | not connected | address 0x68 |

The firmware wakes the MPU-6050, sets a 200 Hz sample rate with its ~94 Hz low-pass filter, and uses the ±8 g accelerometer range so foot impacts do not clip. Any WHO_AM_I value is accepted as long as the chip answers, because many GY-521 boards carry MPU-6050 clones with a different ID.

### Bring-up checklist

1. Program the board from MPLAB X. Watch the `imu_ok` field of the `I,...` lines in a terminal: it should read 1 within half a second.
2. Check the direction: send a larger angle and watch the pot field rise while the red (forward) LED is on. If it falls, set `MOTOR_DIR_INVERT` to 1. If the pot's ends do not read 0 and 4095, build with `RX_RAW_BYTE` = 0, send `C` at both ends of travel and copy the raw readings into `POS_ADC_MIN` and `POS_ADC_MAX`. (Open-loop build: command 90° and set `MOTOR_DEG_PER_S` = old value × angle turned ÷ 90.)
3. Send single bytes from a USB-serial adapter, or from the PC through the Nano's own USB port with a `HUB_ON_CDC` build (for example 0x0A, 0x5A, 0xB4 for 10°, 90° and 180°): the shaft turns to each angle, with the red LED on while it drives forward and the yellow LED while it reverses. If it turns the wrong way, set `MOTOR_DIR_INVERT` to 1.
4. Check the `I,...` lines in the terminal: with the board lying flat, `az` reads about 1000 mg.
5. If no bytes arrive, check the receive path with a loopback: jumper TP7 to TP6 (or ribbon pins 1 and 2 at the far end of the cable) with the motor disconnected; a `MONITOR_ON_CDC` build then shows the board's own text coming back.
6. Connect the ribbon cable to the main Nano and enter joint angles on its IR remote (★, three angles with OK after each).

### ASCII commands (`RX_RAW_BYTE` = 0, bench and calibration)

| Command | Action |
|---|---|
| `M<deg>` | Move the joint to an angle in degrees (for example `M90`, `M-10`) |
| `S` | Stop: driver off, safe state |
| `E` | Clear a fault and return to IDLE |
| `Q` | Send a status line now |
| `C` | Calibration dump: raw position ADC, raw current ADC, current offset |

In this mode the board answers each command with `OK` or `ERR,<reason>` and sends a status line
`D,<angle_x10>,<target_x10>,<state>,<motor_mA>,<peak_jerk>,<impulse>,<peak_mg>,<imu_ok>` every 50 ms.
The `C` command is used to calibrate pot P-3: its raw readings at both ends of travel go into `POS_ADC_MIN` and `POS_ADC_MAX`.

### Test results (11 Dec 2026)

**Debugger (MPLAB X, PKOB nano, target at 3.3 V; variables read in the Watches window)**

| Test | Result |
|---|---|
| MPU-6050 detected (`g_imu_ok`) | Pass: true |
| Acceleration with the module at rest | ax = −859, ay = −125, az = −425 mg; magnitude ≈ 966 mg (≈ 1 g, module tilted) |
| Unplugged ribbon, about 50 s | Pass after the RC7 pull-up fix: no stray target |
| Angle 90 written into the target, as a hub byte would | Pass: estimate reached 89.7°, state HOLD, motor off |

**PC as the main Nano (`HUB_ON_CDC` build: single bytes sent from the PC through the Nano's USB port)**

| Test | Result |
|---|---|
| IMU line rate and status | Pass: 20 lines/s, `imu_ok` = 1, about 0.98 g at rest |
| Bytes 30, 90, 0 | Pass: motor drove and stopped at estimates of 28.6°, 89.0° and 0.6° |
| Bytes 90, 180, 90, 0 | Pass: estimates 89.7°, 178.7°, 91.0° and 1.3° |
| Speed calibration | At 650 °/s a 90° command turned the shaft only about 60°, so `MOTOR_DEG_PER_S` was set to 650 × 60/90 ≈ 433 °/s |
| Pot P-3 range | Reads rail to rail: raw 0 to 4095 across its travel (≈ 0&ndash;270°) |

**Link with the main Nano (`MONITOR_ON_CDC` build, direct ribbon, 9600 8N1)**

| Test | Result |
|---|---|
| Angles entered on the main Nano's IR remote | Pass: clean bytes 10, 10, 20, 10 and 198 received, no framing errors |
| Motor follows the hub | Pass: target 10.0° held at an estimated 11.2°; later target 60.0° held at 61.4° |
| Loopback TP7 → TP6 | Pass (after reseating the Nano): the board decoded its own output |
| Loopback through J2 and the ribbon (pins 1 and 2 jumpered at the far end) | Pass: 457 of 462 bytes clean; the 5 garbled bytes came from making and breaking the jumper |

**Issues found and fixed**

* **Floating RX pin.** With the ribbon unplugged, RC7 floated and produced a stray byte that set a 5° target. Fixed in firmware: RC7's weak pull-up is on and bytes with a framing error are dropped.
* **Intermittent RC7 contact.** After the USB cable had been replugged many times, the Nano was no longer fully seated in its sockets and the loopback failed or passed only in short bursts. Reseating the Nano fixed it.
* **Noise bursts while the ribbon was moved.** Plugging or wiggling the ribbon produced about 0.7 s of junk bytes, and the motor followed the last one. The ribbon must be seated before the main Nano sends.
* **Daisy chain.** At first the main Nano's bytes did not arrive when routed through the teammates' boards, while a direct ribbon worked. With the chain reseated (Preston → Akshan → Bexx → my board), the bytes arrived: a 60° command came through and the motor held at an estimated 61.4°.
* **PPS output kept after a reset.** A test build's mapping of the UART output to RF0 survived the reset after programming, so the normal build now clears RF0's mapping explicitly.
* **Motor speed.** The first estimate (650 °/s) was too high; measured and corrected to 433 °/s (above).

**Closed loop on P-3 (pot coupled to the motor):** the firmware is built but has not yet been run on the board. Still to check: the motor turns the pot in the right direction, it stops within ±3° of a commanded angle, and the full sequence again once U3 is replaced.

## Subsystem verification build (bidirectional motor test)

The test set for my subsystem is the **bidirectional motor**: run one direction, run the opposite direction, and change direction when a pin changes state (pushbutton SW1).

The DRV8833 (U3) on my board failed during bring-up. Its internal VINT (pin 14) and charge-pump (VCP, pin 11) rails were dead, even though VM, nSLEEP and GND were correct. Until a new DRV8833PWPR is fitted, the motor test uses an L298N module as a bench stand-in. The subsystem verification used this bench build:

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
