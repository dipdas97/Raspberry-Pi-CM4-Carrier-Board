# Raspberry Pi CM4 Carrier Board (Step3-Final)

A custom carrier board PCB designed in KiCad for a **Raspberry Pi Compute Module 4 (CM4)**, featuring high-density CM4 board-to-board connectors, multi-rail power regulation, RTC backup, Ethernet connectivity, and peripheral/expansion headers.

## Board & Subsystem Overview
- **Compute Module Interface:** Dual high-density CM4 board-to-board connectors with four mounting holes and differential/high-speed signal routing
- **Power Supply & Regulation:** Barrel power input with multi-stage buck/regulator ICs (`U1`, `U5`, `U13`, `U15`, `U16`), power inductors (`L1`, `L2`), and bulk/decoupling capacitors across the board
- **RTC & I/O Interfaces:** Coin-cell RTC holder (`BT1`) with crystal/backup circuit, Ethernet connector, and multiple pin/ribbon/expansion headers (`J1`–`J20`) with test points

## Repository Files
- `*.kicad_pro`, `*.kicad_sch`, `*.kicad_pcb` — KiCad project, schematic, and PCB layout files
- `*.gbr` — Gerber fabrication files (`F_Cu`, `In1_Cu`, `In2_Cu`, `B_Cu`, `F_Mask`, `B_Mask`, `F_Silkscreen`, `B_Silkscreen`, `Edge_Cuts`)
- `*.drl` & `*.gbrjob` — Drill and Gerber job files
- `Step3-Final.jpg` — 3D PCB preview image

## Status
- Schematic capture, PCB layout with DRC verification, 3D preview, and Gerber/drill outputs prepared in KiCad (excluding `*.lck`, `*.kicad_prl`, and `*_Paste.gbr`).
```[cite: 17]
