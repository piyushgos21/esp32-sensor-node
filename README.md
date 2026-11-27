[README.md](https://github.com/user-attachments/files/35522848/README.md)
# Environmental & Motion Sensor Node

> A portable ESP32 sensor node on a custom two-layer PCB, designed in Altium Designer for the AMP Lab at Virginia Tech.

**Status — November 27, 2026:** The main schematic blocks are drawn and under review. Many parts have been requested for ordering; PCB layout, assembly, and hardware testing are still ahead.

## Project Overview

This board will measure temperature, humidity, pressure, acceleration, and angular velocity, display live readings on an OLED, and transmit data over Wi-Fi or Bluetooth LE. It is designed around an ESP32-WROOM-32E-N4, with USB-C power and a rechargeable 500 mAh LiPo battery.

This is my first complete custom PCB project. My goal is to work through schematic design, PCB layout, assembly, firmware, and debugging in the AMP Lab. I also want to produce timestamped sensor data for future motion-classification work; training a machine-learning model is outside this project's scope.

## Current Design

| Block | Implementation |
|---|---|
| Controller | ESP32-WROOM-32E-N4 with 4 MB flash and PCB antenna |
| Environmental sensor | BME280 breakout: temperature, humidity, and pressure |
| Motion sensor | MPU-6050 breakout: acceleration and angular velocity |
| Display | SSD1306 0.96-inch I²C OLED |
| Sensor connections | Socketed module headers on a shared 3.3 V I²C bus |
| Power and charging | USB-C input, BQ24074 charger with power path, and 500 mAh single-cell LiPo |
| Regulation | TLV1117LV33DCYR 3.3 V LDO |
| Programming | External **3.3 V logic** USB-to-UART adapter through J3, with RESET and BOOT buttons |
| Debug access | Seven test points for power rails, ground, SDA, and SCL |

USB-C is for **power and charging only**. The onboard USB-to-UART bridge was removed to simplify the first revision. Initial power testing will use a suitable 5 V wall adapter; this revision does not negotiate computer USB power or implement USB suspend handling.

### Schematic

[![Environmental and Motion Sensor Node schematic, revision 0.1](./schematic-rev0.1.png)](./schematic-rev0.1.png)

*Current schematic draft — click to enlarge. Battery connector wiring, final footprint checks, and power-budget review remain before fabrication.*

## Parts List

Current selections as of **November 27, 2026**. Quantities are per board, excluding spares. This is a working BOM, not a final manufacturing release.

### Main Components and Connectors

| Reference | Component | Qty | Part number |
|---|---|---:|---|
| U1 | ESP32 module, 4 MB flash | 1 | ESP32-WROOM-32E-N4 |
| U2 | LiPo charger with power path | 1 | BQ24074RGTR |
| U3 | 3.3 V LDO regulator | 1 | TLV1117LV33DCYR |
| J1 | USB-C receptacle | 1 | 10174570-00A11LF |
| J2 | Two-pin JST-PH battery connector | 1 | B2B-PH-K-S(LF)(SN) |
| J3 | Three-pin UART programming header | 1 | TSW-103-07-G-S |
| J4 | BME280 socket, 1×6, 2.54 mm | 1 | 61300611821 |
| J5 | MPU-6050 socket, 1×8, 2.54 mm | 1 | 61300811821 |
| J6 | OLED socket, 1×4, 2.54 mm | 1 | 61300411821 |
| SW1, SW2 | RESET and BOOT buttons | 2 | B3U-1000P |
| TH1 | 10 kΩ battery-temperature thermistor | 1 | 103AT-2 |

<details>
<summary><strong>Resistors and capacitors</strong></summary>

| Reference | Value / purpose | Qty | Part number |
|---|---|---:|---|
| R1, R2, R7 | 10 kΩ pull-ups | 3 | RC0805FR-0710KL |
| R3, R4 | 5.1 kΩ USB-C CC pull-downs | 2 | RC0805FR-075K1L |
| R5 | 3.57 kΩ charge-current setting | 1 | RC0805FR-073K57L |
| R6 | 3.16 kΩ input-current setting | 1 | RC0805FR-073K16L |
| R8, R9 | 4.7 kΩ optional I²C pull-ups | 2 optional | RC0805FR-074K7L |
| C1 | 100 nF decoupling | 1 | CL21B104KBCNNNC |
| C2, C5, C6, C7, C8 | 10 µF, 16 V | 5 | GMC21X7R106M16NT |
| C3, C4 | 1 µF, 16 V | 2 | GRM21BR71C105KA01L |

R8 and R9 are **DNP (do not populate) initially**, pending checks of the modules' existing pull-ups. TP1–TP7 are PCB copper test pads and require no purchased components.

</details>

### Modules and Battery

| Item | Qty per board | Selection |
|---|---:|---|
| BME280 breakout | 1 | [Six-pin 3.3 V module](https://www.amazon.com/dp/B0DHPCFJD6) |
| MPU-6050 breakout | 1 | [Eight-pin module](https://www.amazon.com/dp/B0HF431N5W) |
| SSD1306 OLED | 1 | [ELEGOO I²C display](https://www.amazon.com/dp/B0D2RMQQHR) |
| 3.7 V, 500 mAh LiPo | 1 | LJ503035; connector polarity and battery ratings to verify |

An external USB-to-UART adapter with **3.3 V signal levels** is also needed for programming. Module dimensions and connector orientation will be checked against the actual parts before PCB fabrication.

**Budget:** The original proposal estimate was $85.50. Actual costs will be updated after orders and PCB fabrication are confirmed.

## What I Hope to Learn

- Design and verify schematics, footprints, and a two-layer PCB in Altium.
- Build a battery-powered system with charging, regulation, and useful debug access.
- Write firmware for multiple I²C devices, a display, and wireless data transfer.
- Assemble and bring up the board in stages, documenting measurements and fixes.

## Timeline and Milestones

| Milestone | Target Date | Status |
|---|---|---|
| Proposal approved by the AMP Lab | Oct 30, 2026 | Complete |
| Repository and initial README | Nov 1, 2026 | Complete |
| Initial design and schematic complete | Dec 15, 2026 | In progress — final checks remain |
| PCB layout complete and boards ordered | Jan 15, 2027 | Not started |
| Prototype assembled | Feb 15, 2027 | Not started |
| Testing and bring-up | Mar 1, 2027 | Not started |
| Project completion | Mar 15, 2027 | Not started |

## Progress Log

### 2026-10-30

Presented my Environmental & Motion Sensor Node project proposal to the AMP Lab and received approval. The proposal covered the system concept, learning goals, preliminary components and budget, and the plan for designing and building a custom PCB.

### 2026-11-01

Created this repository and wrote the initial README to document the project overview, learning goals, and planned milestones.

### 2026-11-06

Updated the README and began the Altium schematic. I wired the ESP32 supply, decoupling capacitors, and manual RESET/BOOT controls. I replaced the unavailable 10 µF capacitor and linked its local schematic symbol to a PCB footprint. During validation I found and removed a wire that bypassed the GPIO0 pull-up resistor.

### 2026-11-07

I changed the USB-to-UART bridge to the MCP2200-I/SS and connected its TX and RX pins to the ESP32. I added the 12 MHz resonator and corrected its symbol pin types after Altium reported conflicting outputs. I wired the USB-C data contacts for both plug orientations, added separate CC pull-downs, and grounded the connector shell. The bridge supply and bypass capacitors are connected to the 3.3 V rail. USB communication has not yet been tested.

### 2026-11-27

- Developed the USB-C/LiPo power circuit with the BQ24074 charger and 3.3 V regulator, and simplified programming to an external UART adapter.
- Connected the sensor and OLED headers, added optional I²C pull-ups and seven test points, and worked through schematic validation and component-library checks.
- Updated the parts list and requested many components for ordering. The schematic is now under final review before moving into PCB layout.

## What's Next

1. Confirm battery polarity and ratings, module fit, and I²C pull-up requirements.
2. Finish footprint and electrical checks, including regulator thermal limits and the ESP32 power budget.
3. Lay out the two-layer PCB, review it, and prepare fabrication files.
4. Bring up the power rails, program the ESP32, then test the sensors, display, and wireless connection.

## Project Files

- [Schematic preview](./schematic-rev0.1.png): Current revision 0.1 draft.
- [Original block diagram](./hero.png): Proposal-stage reference; predates the current power and programming design.
- Altium source files, PCB layout, firmware, manufacturing files, and test results will be added as the project develops.

## Contact

**Piyush Goswami** · [Virginia Tech email](mailto:piyushgos21@vt.edu) · [GitHub](https://github.com/piyushgos21) · [LinkedIn](https://www.linkedin.com/in/piyush-goswami-113b7840a/)
