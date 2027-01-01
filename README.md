# Distance Sensor Module

A 40 × 40 mm drone sensor board that measures height above the ground and sideways movement, and reports over CAN. It combines a laser distance sensor, an optical flow camera and a motion sensor with an STM32 microcontroller.

![3D view of the board](docs/images/board_3d.jpg)

> **Status: design complete, not yet built.** The board passes KiCad's layout checks, but no hardware has been made or tested. This repository contains no firmware.

## Contents

- [Features](#features)
- [Board views](#board-views)
- [How it works](#how-it-works)
- [Connectors](#connectors)
- [Firmware notes](#firmware-notes)
- [Schematics](#schematics)
- [PCB layout](#pcb-layout)
- [Thermal simulation](#thermal-simulation)
- [Manufacturing](#manufacturing)
- [Design checks](#design-checks)
- [Repository layout](#repository-layout)

## Features

| Function | Part | Connection |
|---|---|---|
| Microcontroller | STM32F412CEU (U1) | 8 MHz external oscillator (X1) |
| Distance sensor | Broadcom AFBR-S50LV85D (U6) | SPI2 |
| Optical flow sensor | PixArt PMW3901MB-TXQT (U8) | SPI1 |
| Motion sensor (IMU) | TDK ICM-42688-P (U7) | SPI1 |
| CAN transceiver | NXP TJA1051TK/3 (U2) | CAN1 |
| Input protection | TI LM66100 (U3) | Reverse polarity protection on the 5 V input |
| 3.3 V supply | MPS MPM3811 (U4) | Step-down module, from 5 V |
| 2.0 V supply | Toshiba TCR3UF20A (U5) | Linear regulator for the flow sensor, from 3.3 V |

- Powered with 5 V through either CAN connector
- Two CAN connectors, so boards can be daisy-chained
- CAN termination set by a solder jumper
- Every fitted part is on the top side; only test points are on the back
- Four 3 mm mounting holes, 35 × 35 mm apart

## Board views

| Top (faces the ground) | Back |
|---|---|
| ![Top of the board](docs/images/board_top.png) | ![Back of the board](docs/images/board_bottom.png) |

These are computer renders. The 3D models of U4, U8 and J3 are simplified.

## How it works

```mermaid
flowchart LR
    J["CAN connectors J1, J2"] -- 5 V --> U3["Reverse polarity protection U3"]
    U3 -- 5 V --> U4["3.3 V regulator U4"]
    U3 -- 5 V --> U6["Distance sensor U6"]
    U3 -- 5 V --> U2["CAN transceiver U2"]
    U4 -- 3.3 V --> U1["STM32F412 U1"]
    U4 -- 3.3 V --> U7["Motion sensor U7"]
    U4 -- 3.3 V --> U5["2.0 V regulator U5"]
    U5 -- 2.0 V --> U8["Optical flow sensor U8"]
    U6 <-- SPI2 --> U1
    U7 <-- SPI1 --> U1
    U8 <-- SPI1 --> U1
    U1 <-- CAN1 --> U2
    U2 <-- CAN bus --> J
    U1 <-- "SWD, UART" --> J3["Debug connector J3"]
```

## Connectors

### J1 and J2: CAN and power (JST GH, 4-pin)

Both connectors are wired the same way.

| Pin | Signal |
|---|---|
| 1 | 5 V |
| 2 | CAN high (`CAN_P`) |
| 3 | CAN low (`CAN_N`) |
| 4 | GND |

### J3: debug (JST SH, 6-pin)

| Pin | Signal |
|---|---|
| 1 | 3.3 V |
| 2 | UART TX, from the board (PA2) |
| 3 | UART RX, to the board (PA3) |
| 4 | SWDIO |
| 5 | SWCLK |
| 6 | GND |

### JP1: CAN termination

JP1 is open by default, so termination is off. Bridge it with solder only if this board is at one end of the CAN bus. That connects the 120 Ω resistor R9 across the bus.

### Test points (on the back)

| Point | Signal | Point | Signal |
|---|---|---|---|
| TP1 | VBUS_SENSE (PA0) | TP6 | NRST |
| TP2 | I2C1_SCL (PB6) | TP7 | BOOT0 |
| TP3 | I2C1_SDA (PB7) | TP8 | U3 status |
| TP4 | PC15 | TP9 | U6 CLK+ |
| TP5 | PH1 | TP10 | U6 CLK− |

## Firmware notes

| Function | Pins |
|---|---|
| SPI1 (IMU and flow sensor) | SCK PA5, MISO PA6, MOSI PA7 |
| IMU | CS PA4, interrupt PB0, FSYNC PA11 (TIM1_CH4) |
| Flow sensor | CS PB5, motion PB2 |
| SPI2 (distance sensor) | SCK PB10, MISO PB14, MOSI PB15 |
| Distance sensor | CS PB12, interrupt PB4 |
| CAN1 | RX PB8, TX PB9, silent mode PA9 |
| USART2 | TX PA2, RX PA3 |
| LEDs | red PB3, blue PA8 |

- **Clock:** the external oscillator is 8 MHz, into PH0.
- **CAN starts in silent mode.** Drive PA9 low before transmitting.
- **LEDs run from 5 V and light when the pin is low.** Use open-drain outputs, or they may glow faintly when off.
- **Flow sensor direction:** set the X and Y axes to match how U8 sits on the board.

## Schematics

[All sheets as a PDF](manufacturing/distance_sensor_schematic.pdf)

### Microcontroller
![Microcontroller schematic](docs/images/schematic_mcu.png)

### Distance sensor
![Distance sensor schematic](docs/images/schematic_distance_sensor.png)

<details>
<summary><b>Other sheets:</b> flow sensor, IMU, CAN and power</summary>

#### Optical flow sensor
![Optical flow sensor schematic](docs/images/schematic_optical_flow.png)

#### Motion sensor
![IMU schematic](docs/images/schematic_imu.png)

#### CAN
![CAN schematic](docs/images/schematic_can.png)

#### Input protection
![Input protection schematic](docs/images/schematic_input_protection.png)

#### 3.3 V regulator
![3.3 V regulator schematic](docs/images/schematic_regulator_3v3.png)

#### 2.0 V regulator
![2.0 V regulator schematic](docs/images/schematic_regulator_2v0.png)

</details>

## PCB layout

![The four copper layers](docs/images/copper_layers.png)

All four layers are drawn as seen from the top.

- Solid ground and 3.3 V planes on the inner layers, with no signal tracks cut into them
- Motion sensor at the centre of the board
- Decoupling capacitors close to the chips they support
- About 2.5 mm of clear space between the flow sensor and the nearest capacitors

Most of the routing was done with the Freerouting autorouter.

## Thermal simulation

> **These images are simulated. They are not thermal camera photos.** They use the board's real copper layout, but the power figures are estimates. Measure a real board before relying on them.

### Normal use, about 0.5 W
![Simulated temperatures in normal use](docs/images/thermal_normal.png)

### High load, about 1.2 W
![Simulated temperatures at high load](docs/images/thermal_high_load.png)

The colour scales differ between the two images.

| | Normal use | High load |
|---|---|---|
| Hottest point (under U6, the distance sensor) | 43 °C | 70 °C |
| Board average | 41 °C | 63 °C |
| Hottest point with poor airflow (half the cooling) | 58 °C | 107 °C |
| Hottest point with a light breeze (double the cooling) | 35 °C | 50 °C |

The heat spreads evenly, so airflow matters more than any single hot spot. **Avoid running at high load in a sealed enclosure.**

<details>
<summary><b>Assumptions</b></summary>

| Part | Normal (W) | High (W) |
|---|---|---|
| U6 distance sensor | 0.17 | 0.50 |
| U2 CAN transceiver | 0.10 | 0.25 |
| U1 microcontroller | 0.10 | 0.20 |
| U4 3.3 V regulator losses | 0.035 | 0.09 |
| U8 flow sensor | 0.03 | 0.05 |
| U5, U3, U7, X1, LEDs and their resistors | 0.05 | 0.11 |
| **Total** | **0.49** | **1.20** |

- 25 °C surroundings, with cooling of 10 W/m²K on each side (still air)
- Steady state, solved on a 0.2 mm grid across all four copper layers, including the vias
- Temperatures are for the board surface. The inside of each chip will be hotter.
- Heat leaving through cables, screws or the tops of the parts is ignored
- The model's heat in and heat out balance, and its average matches a hand calculation

</details>

## Manufacturing

Everything needed to order is in [`manufacturing/`](manufacturing/):

| File | Use |
|---|---|
| [`distance_sensor_gerbers.zip`](manufacturing/distance_sensor_gerbers.zip) | Board layers and drill file |
| [`distance_sensor_bom.csv`](manufacturing/distance_sensor_bom.csv) | Parts list |
| [`distance_sensor_placement.csv`](manufacturing/distance_sensor_placement.csv) | Part positions for assembly |
| [`distance_sensor_schematic.pdf`](manufacturing/distance_sensor_schematic.pdf) | Schematic |

| Setting | Value |
|---|---|
| Size | 40 × 40 mm, 1.6 mm thick |
| Layers | 4 |
| Minimum clearance | 0.15 mm |
| Smallest drilled hole | 0.3 mm |
| Assembly | Top side only; U6 is through-hole |

### Before you order

- [ ] Check U4's pin numbers against the MPM3811 datasheet, and U8's MOTION pin (15) against the PMW3901 datasheet
- [ ] Review the 5 V, CAN and U4 areas of the layout
- [ ] Check that the flow sensor's lens fits
- [ ] Choose the two LEDs and confirm U1's full order code
- [ ] Check hole shapes and part rotation in the board maker's preview

For the first power-up, use a current-limited 5 V supply and check the 3.3 V and 2.0 V rails before connecting the board to a drone.

## Design checks

Checked with KiCad 9.0.9:

- **Layout (DRC):** 0 errors, 0 missing connections and 0 differences from the schematic. There are 73 warnings, for library differences and overlapping labels.
- **Schematic (ERC):** 12 errors remain. They come from missing power flags and pin types in the part libraries, not from wiring faults.

## Repository layout

| Path | Contents |
|---|---|
| `distance_sensor_module.kicad_pro` | KiCad project; open this one |
| `*.kicad_sch`, `*.kicad_pcb` | Schematic sheets and board |
| `manufacturing/` | Files for ordering |
| `models/` | 3D models |
| `docs/images/` | Images used here |
| `distance_sensor_module-backups/` | Older KiCad backups |

Open the project with KiCad 9 or later. Install KiCad's 3D model library to see every part in the 3D view.
