# MadCanSat-powerBench

> Power and prototyping board for the [MadCanSat](https://github.com/Madjogger1202/MadCanSat) stack: battery switch, **+5 V** and **+12 V** boost rails and a large through-hole breadboard area for your own payload.

<p align="center">
  <img src="img/top.png" alt="MadCanSat-powerBench — top side" width="46%" />
  <img src="img/bottom.png" alt="MadCanSat-powerBench — bottom side" width="46%" />
</p>
<p align="center"><i>Board preview (top / bottom) generated from the KiCad board file</i></p>

---

## Overview

powerBench has the same 60 mm outline, mounting holes and stack connectors as the MadCanSat main board.  
It takes a battery, switches it with a slide switch through a load switch IC and produces two boosted rails for the rest of the stack. Roughly half of the board is a 2.54 mm prototyping grid, with the MCU signals of the main board available right next to it on the stack headers.

---

## What's on the board

| Block | Part | Purpose |
|:--|:--|:--|
| Power switch | **TPS22975** load switch + slide switch | Turns the battery rail (`VBAT`) on and off |
| +5 V rail | **TPS61088** boost converter | `VBAT` → +5 V |
| +12 V rail | **TPS61088** boost converter | `VBAT` → +12 V |
| Indication | 3× LED | Power indication |
| Prototyping area | 2.54 mm through-hole grid | Custom payload circuits |
| Battery input | 4-pin socket | 2× battery +, 2× GND |

---

## Power tree

```
Battery ── slide switch + TPS22975 ──► VBAT ──┬── TPS61088 ──► +5 V  (stack connector J4)
                                              └── TPS61088 ──► +12 V (stack connector J2)
```

---

## Stack connectors

| Connector | Pin 1 → 10 |
|:--|:--|
| J3 (1×10) | 3V3, 3V3, `I2C_SCL`, `I2C_SDA`, GPIO7, GPIO14, GPIO15, GPIO16, GND, GND |
| J4 (1×10) | +5V, +5V, GPIO17, GPIO18, GPIO19, GPIO26, GPIO27, GPIO28, GPIO29, GND |
| J2 (1×4) | +12V, +12V, GND, GND |
| J1 (1×4) | Battery +, Battery +, GND, GND |

GPIO numbers refer to the RP2040 on the MadCanSat main board.

---

## Specifications

| Parameter | Value |
|:--|:--|
| Board outline | 60 × 60 mm, round with flats (CanSat form factor), 4 mounting holes |
| Layers | 2 |
| Thickness | 1.6 mm |
| Components | 55 + prototyping grid |
| Revision | rev0 |

---

## Repository structure

```
MadCanSat-powerBench.kicad_sch   — schematic
MadCanSat-powerBench.kicad_pcb   — PCB layout
img/                             — board previews
```

---

## Development environment

- **Schematic & PCB:** KiCad 9

---

*by [@madjogger](https://t.me/madjogger)*
