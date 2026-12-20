<div align="center">

<img src="docs/banner.png" alt="CAN Bus I/O Controller" width="100%"/>

**CAN-bus I/O controller with isolated outputs. A 4-layer, ≈ 90 × 114 mm PCB layout with 160 parts and 161 nets, placed and routed in Siemens PADS Professional.**

![layers](https://img.shields.io/badge/layers-4-a855f7?style=for-the-badge)
![parts](https://img.shields.io/badge/parts-160-3b82f6?style=for-the-badge)
![nets routed](https://img.shields.io/badge/nets%20routed-161%2F161-22c55e?style=for-the-badge)
![vias](https://img.shields.io/badge/vias-237-f97316?style=for-the-badge)
![PADS](https://img.shields.io/badge/PADS-Professional-0F4C81?style=for-the-badge)

</div>

---

<img src="docs/screenshots/all.png" alt="PADS Professional screenshot, all layers" width="100%"/>
<sub>Screenshot from PADS Professional with all layers shown.</sub>

## Overview

This is a **CAN bus I/O controller**: a **CAN node** that switches **isolated outputs** on command from the bus. It's laid out on **4 layers** in **Siemens PADS Professional**, with 160 parts on both sides of 90 × 114 mm, 237 vias and a **power layer split into 5 planes**. Modules like this are used in **industrial automation, machinery, vehicles and building control**, anywhere a central controller drives distributed I/O over a robust two-wire **CAN** network.

## Highlights

- 4-layer board with parts on both sides (99 top, 61 bottom).
- 4.5 m of traces in 2,229 segments, from 3.9 mil at fine-pitch pins up to 39.4 mil for power.

> **About this repo.** This is a layout portfolio piece. The circuit belongs to its owner, so the repo shows **the layout only**: screenshots from PADS, images drawn from the board geometry, and the numbers behind them. No schematic, netlist, part numbers or project files are included. The other boards are collected in [pads-professional-pcb-layouts](https://github.com/Prateek-elec/pads-professional-pcb-layouts).

## Screenshots from PADS Professional

These are screenshots of the finished layout, taken in PADS Professional. The image at the top shows all layers together.

<table>
<tr><td align="center" width="50%"><img src="docs/screenshots/L1.png" alt="Top layer"/><br/><sub>Top layer</sub></td><td align="center" width="50%"><img src="docs/screenshots/L2.png" alt="Layer 2"/><br/><sub>Layer 2</sub></td></tr>
<tr><td align="center" width="50%"><img src="docs/screenshots/L3.png" alt="Layer 3"/><br/><sub>Layer 3</sub></td><td align="center" width="50%"><img src="docs/screenshots/bottom.png" alt="Bottom layer"/><br/><sub>Bottom layer</sub></td></tr>
</table>

## At a glance

| | |
|---|---|
| Layers | 4 |
| Size | ≈ 90 × 114 mm (measured from the copper; no final outline drawn) |
| Area | 102.7 cm² |
| Parts | 160 (99 top, 61 bottom) |
| Pins | 639 SMD, 159 through-hole |
| Nets | 161 (161 fully routed) |
| Trace length | 4.50 m in 2,229 segments |
| Vias | 237 |
| Density | 1.56 parts/cm², 7.77 pins/cm², 2.31 vias/cm² |

## Layer stackup

| Layer | Role | Traces | Main direction | Widths | Copper areas |
|---|---|---|---|---|---|
| L1 (top) | Signal | 2.84 m, 1,541 segments | horizontal (34% H / 32% V / 34% 45°) | 3.9–39.4 mil | 4 ground planes, 4 power pours |
| L2 (inner) | Signal | 0.53 m, 106 segments | horizontal (64% H / 13% V / 23% 45°) | 3.9–3.9 mil | 4 ground planes |
| L3 (inner) | Plane | – | – | – | 5 power planes |
| L4 (bottom) | Signal | 1.12 m, 582 segments | vertical (30% H / 41% V / 29% 45°) | 3.9–39.4 mil | 4 ground planes, 3 power pours |

## Routing analysis

<img src="docs/charts.png" alt="Trace width and per-layer direction charts" width="100%"/>

| Width class | Share of trace length |
|---|---|
| Fine (under 8 mil), for fine-pitch pins and escapes | 94% |
| Signal (8–20 mil) | 4% |
| Power (20 mil and up) | 2% |

The most-used width is **3.9 mil**. On the outer layers, L1 runs mostly horizontal and L4 mostly vertical. Of the 1,683 trace corners, **76% are 45° bends**, 378 are 90° and 14 are sharper than 90°.

## Vias

| | |
|---|---|
| Total | 237 |
| Padstacks | `V0.6/0.3` × 205, `V0.8/0.5` × 26, `V1.2/0.8` × 6 |
| Spans | L1–L4 × 237 |
| Density | 2.31 per cm² |

## Design rules

| Rule | Value |
|---|---|
| Minimum trace width | 3.9 mil |
| Typical trace width (net class) | 3.9 mil |
| Maximum trace width | 118.1 mil |
| Board keep-outs | 18 |

## Placement

<img src="docs/placement.png" alt="Placement by side" width="100%"/>

99 parts on the top side and 61 on the bottom, 1.56 parts per cm².

## Every layer (rendered from exported data)

<table>
<tr>
<td width="50%"><img src="docs/layer_L1.png" alt="Layer L1"/><br/><sub><b>L1</b> (top)</sub></td>
<td width="50%"><img src="docs/layer_L2.png" alt="Layer L2"/><br/><sub><b>L2</b> (inner)</sub></td>
</tr>
<tr>
<td width="50%"><img src="docs/layer_L3.png" alt="Layer L3"/><br/><sub><b>L3</b> (inner)</sub></td>
<td width="50%"><img src="docs/layer_L4.png" alt="Layer L4"/><br/><sub><b>L4</b> (bottom)</sub></td>
</tr>
</table>

## How the images were made

The board was opened read-only in PADS Professional through its automation interface. Traces, vias, pads, plane outlines and part outlines were exported, then drawn and measured with Python and matplotlib. Nothing was changed or saved in the board. The screenshots in this README come straight from PADS Professional; any silkscreen text that names the client's product was blacked out.

## FAQ

<details><summary><b>How should CAN bus traces be routed?</b></summary>

Route CANH and CANL as a tight differential pair to the connector, keep the stub to the transceiver short, and put the termination resistor (120 Ω) near the connector if the node can be at the end of the bus.

</details>

<details><summary><b>Why split the power layer into 5 planes?</b></summary>

Each supply (logic, isolated side, output drivers and so on) gets its own copper area on one layer, so each rail has low impedance without needing an extra layer per rail.

</details>

## Related searches

If you were looking for any of these, you are in the right place: **CAN bus IO controller PCB** · **CAN node board layout** · **isolated output CAN module** · **4 layer industrial PCB** · **CAN bus PCB design** · **PADS Professional layout example**.

**Similar boards:** [UART to CAN (DroneCAN) adapter](https://github.com/Prateek-elec/uart-to-can-gps-adapter) · [Isolated output module](https://github.com/Prateek-elec/isolated-digital-output-module-pcb) · [Isolated input module](https://github.com/Prateek-elec/isolated-digital-input-module-pcb)

## More layouts

<table>
<tr>
<td width="33%" align="center"><a href="https://github.com/Prateek-elec/pads-professional-pcb-layouts"><img src="https://raw.githubusercontent.com/Prateek-elec/pads-professional-pcb-layouts/main/docs/banner.png" alt="All PADS layouts"/></a><br/><sub><b><a href="https://github.com/Prateek-elec/pads-professional-pcb-layouts">All 17 PADS layouts</a></b></sub></td>
<td width="33%" align="center"><a href="https://github.com/Prateek-elec/fpga-ddr2-sodimm-board"><img src="https://raw.githubusercontent.com/Prateek-elec/fpga-ddr2-sodimm-board/main/docs/banner.png" alt="FPGA + dual DDR2 board"/></a><br/><sub><b><a href="https://github.com/Prateek-elec/fpga-ddr2-sodimm-board">14-layer FPGA + DDR2 board</a></b></sub></td>
<td width="33%" align="center"><a href="https://github.com/Prateek-elec/pcbly-toolkit"><img src="https://raw.githubusercontent.com/Prateek-elec/pcbly-toolkit/main/docs/banner.png" alt="PCBly PCB calculator"/></a><br/><sub><b><a href="https://github.com/Prateek-elec/pcbly-toolkit">PCBly PCB calculator</a></b></sub></td>
</tr>
</table>

---

<div align="center">

**If this layout helped you, drop a ⭐.**

[![Follow](https://img.shields.io/badge/follow-@Prateek--elec-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Prateek-elec)

Designed by Prateek Sarkar, freelance PCB designer · [Need a board like this? Get in touch](mailto:prateeksarkar07@gmail.com?subject=PCB%20design%20enquiry) · [More projects](https://github.com/Prateek-elec)

</div>
