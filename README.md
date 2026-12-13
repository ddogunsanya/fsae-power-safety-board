# FSAE Power & Safety Board

Power & Safety Board for UT Dallas's Formula SAE car. It monitors the BMS and IMD fault signals and latches a fault in hardware using 74HC-series logic. Designed in KiCad, from schematic to a two-layer PCB.

## Schematic

![Schematic](Kicad%20Schematic%20Safety%20Powerboard%20Picture.png)

## PCB layout

![PCB layout](Kicad%20PCB%20Safety%20powerboard.png)

## Overview

This board is part of the electrical system of the UTD Formula SAE car. It watches the **BMS** (Battery Management System) and **IMD** (Insulation Monitoring Device) fault signals. When either one indicates a fault, the board latches that fault, so the fault stays flagged even if the cause has already cleared. The latch is cleared only by a power cycle. All of the detection and latching is done with discrete 74HC logic gates, with no microcontroller.

This board (PCB 1) outputs logic-level control signals, **FAULT_LATCHED** and **QBAR**, on J4. These drive the red and green indicator LEDs on PCB 2, the Display & Communication Board, which holds the LED drivers (MOSFETs and current-limiting resistors). These are the status lights the rules require so the team can see the high-voltage safety state.

**Designer:** DD Ogunsanya, Electrical Engineering, The University of Texas at Dallas

## Specifications

| Parameter | Value |
| --- | --- |
| Input voltage | 12 V (J1) |
| Regulated logic supply | 5 V (AMS1117-5.0 LDO) |
| Faults monitored | BMS fault (J2) and IMD fault (J3) |
| Fault logic | 74HC00 quad NAND (detection), 74HC02 quad NOR (latch and output control) |
| Reset method | Power cycle only: removing the 12 V input lets the 5 V rail collapse and clears the latch (no reset button or external reset input) |
| PCB layers | 2 (top and bottom copper) |

## Hardware overview

### 1. Power input and protection

The 12 V supply enters at **J1** and goes through a **500 mA polyfuse (F1)** for overcurrent protection. A **P-channel MOSFET (Q1)** provides reverse-polarity protection, so connecting the supply backwards doesn't damage the board. **R1 (10 kΩ)** and a **12 V zener diode (D1)** protect the MOSFET's gate. A **bidirectional TVS diode (D2, SMBJ16CA)** clamps voltage transients, and **C1 (47 µF)** provides bulk capacitance. The result is the protected rail **+12V_PROT**.

### 2. 5 V regulation

**U1**, an **AMS1117-5.0** linear regulator, steps +12V_PROT down to **+5V** for the logic ICs. It is supported by **C4 (10 µF)**, **C3 (100 nF)**, and **C2 (100 nF)**.

### 3. Fault inputs

- **J2 (1x02):** BMS fault input. A resistor divider (**R2 15 kΩ** top, **R3 10 kΩ** bottom) scales a 12 V signal down to about 4.8 V, which is safe for the 74HC inputs. **C5 (100 nF)** filters the signal. The result is **bms_ok**.
- **J3 (1x02):** IMD fault input. The same divider (**R4 15 kΩ**, **R5 10 kΩ**) and filter (**C6 100 nF**) produce **IMD_OK**.

Both signals are active-high "OK" signals: a low level means a fault.

### 4. Fault detection and latching

**Detection (U3, 74HC00).** Gate U3A NANDs **bms_ok** and **IMD_OK** to produce **fault_detect**. Because it is a NAND, `fault_detect` goes high whenever either input goes low, i.e. when either the BMS or the IMD reports a fault.

**Latching and outputs (U2, 74HC02).** Two cross-coupled NOR gates (**U2B** and **U2C**) form the SR latch, with the reset input tied permanently to `GND`:

- `FAULT_LATCHED = NOR(GND, QBAR)` — latches high on a fault (drives the red LED on PCB 2)
- `QBAR = NOR(fault_detect, FAULT_LATCHED)` — high when no fault is latched (drives the green LED on PCB 2)

**C7 (100 nF)** decouples U2.

```
 J2 BMS ──► divider + filter ──► bms_ok ──┐
                                          ├──► [ U3A: 74HC00 NAND ] ──► fault_detect ──► [ U2: 74HC02 NOR latch ] ──► FAULT_LATCHED ──► J4
 J3 IMD ──► divider + filter ──► IMD_OK ──┘                                                                   └──► QBAR          ──► J4
```

NOR SR latch truth table:

| S (set) | R (reset) | Q (next) | Meaning |
| :---: | :---: | :---: | --- |
| 0 | 0 | Q | Hold: keeps the previous state |
| 1 | 0 | 1 | Set: fault is recorded |
| 0 | 1 | 0 | Reset: fault is cleared |
| 1 | 1 | 0 | Both outputs low (invalid; not used) |

In this design, `fault_detect` sets the latch. The latch **holds** the fault because of the feedback between the two NOR gates, even after the fault itself goes away. That makes it a simple, hardware-only memory element.

**Reset by power cycle.** There is no reset button or external reset input. Once set, the NOR SR latch stays set for as long as the board has power. Removing the 12 V input lets the 5 V rail collapse, which clears the latch. When power is restored, the board starts in the normal (green) state until a new fault appears. This matches the FSAE requirement that a fault must remain indicated until the tractive system is fully powered down.

### 5. Output connector

**J4** is a 1x06 connector:

| Pin | Signal | Description |
| :---: | --- | --- |
| 1 | +5V | Regulated 5 V supply |
| 2 | GND | Ground |
| 3 | FAULT_LATCHED | Latched fault. Turns the red LED on PCB 2 (Display & Communication Board) on and keeps it on |
| 4 | QBAR | Inverse of FAULT_LATCHED. Turns the green LED on PCB 2 on when there is no latched fault |
| 5 | bms_ok | Scaled BMS status signal |
| 6 | IMD_ok | Scaled IMD status signal |

PCB 1 generates only these logic-level control signals. The LED drivers (MOSFETs and current-limiting resistors) are on PCB 2. The red and green LEDs are the rule-required status lights showing the high-voltage safety state.

## Bill of materials

| Ref | Value / part | Function |
| --- | --- | --- |
| J1 | 12 V input connector | Power input |
| F1 | 500 mA polyfuse | Overcurrent protection |
| Q1 | P-channel MOSFET | Reverse-polarity protection |
| R1 | 10 kΩ | Q1 gate resistor |
| D1 | 12 V zener diode | Q1 gate protection |
| D2 | SMBJ16CA TVS diode | Transient voltage suppression |
| C1 | 47 µF | Bulk input capacitance |
| U1 | AMS1117-5.0 | 5 V LDO regulator |
| C2 | 100 nF | LDO capacitor |
| C3 | 100 nF | LDO capacitor |
| C4 | 10 µF | LDO capacitor |
| J2 | 1x02 connector | BMS fault input |
| R2 | 15 kΩ | BMS divider, top |
| R3 | 10 kΩ | BMS divider, bottom |
| C5 | 100 nF | BMS input filter |
| J3 | 1x02 connector | IMD fault input |
| R4 | 15 kΩ | IMD divider, top |
| R5 | 10 kΩ | IMD divider, bottom |
| C6 | 100 nF | IMD input filter |
| U3 | 74HC00 (DIP-14) | Quad NAND: fault detection |
| U2 | 74HC02 (DIP-14) | Quad NOR: fault latch and output control |
| C7 | 100 nF | U2 decoupling |
| J4 | 1x06 connector | Output |

## PCB layout details

- Two copper layers, with 4 mounting holes, one in each corner.
- The 74HC00 and 74HC02 are through-hole DIP-14 packages.
- Layout updated after simplifying the latch to two NOR gates (`U2B` and `U2C`, removing `U2D`).

## Design process

- **Schematic capture.** Drew the circuit in KiCad's Schematic Editor.
- **Footprint assignment.** Assigned a physical footprint to every symbol before layout.
- **Component placement.** Placed the components on the two-layer board.
- **Two-layer routing.** Routed the board on top and bottom copper.
- **Design changes.** Changed parts of the schematic along the way while doing the layout.

All of this happened in December 2026.

## What I learned

<!-- TODO: Replace these prompts with your own takeaways. -->
How to implement a reliable hardware-only SR latch using cross-coupled 74HC02 NOR gates so a fault is remembered until power is removed, meeting FSAE rules that prohibit programmable logic in the safety path.

Proper input protection and conditioning: P-channel MOSFET reverse-polarity protection with Zener gate clamp, TVS diode for transients, polyfuse, and resistor-divider + RC filter networks to safely interface 12 V fault signals to 5 V logic.

Full KiCad workflow from schematic capture through footprint assignment, component placement, and two-layer routing (including strategic use of vias).

The importance of verifying latch polarity and net-label consistency so the red indicator correctly turns on and stays on during a fault.

## Repository layout

```
fsae-power-safety-board/
├── .kicad_pro                                    # KiCad project file
├── .kicad_sch                                    # KiCad schematic
├── .kicad_pcb                                    # KiCad PCB layout
├── Kicad Schematic Safety Powerboard Picture.png # Schematic image
├── Kicad PCB Safety powerboard.png               # PCB layout image
└── README.md
```

## Opening the project

1. Install KiCad 10.0.
2. Clone this repo and open `.kicad_pro` in KiCad.
3. Open the schematic and PCB from the project manager.

## Status and next steps

- [x] Schematic capture
- [x] Footprint assignment and component placement
- [ ] Export Gerbers and drill files, then send the board to fabrication
- [ ] Assemble the board
- [ ] Bring-up: power on, confirm each fault triggers the latch and lights the red LED, and confirm a power cycle clears the latch and returns the board to the green state

## Tools

- [KiCad](https://www.kicad.org/): schematic capture and PCB layout
