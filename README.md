# MotorPilotPro

2-layer KiCad 10.0 dual-motor driver carrier PCB (`DRV8833` header interface) with flyback protection diodes, decoupling capacitor, and status LEDs.

![MotorPilotPro 3D Render](MotorPilotPro.png)

## Board Specifications

- **CAD Tool:** KiCad 10.0 (`eeschema` / `pcbnew` 10.0.5)
- **Dimensions:** 65.55 mm × 55.55 mm
- **Layers:** 2-layer (`F.Cu`, `B.Cu`)
- **Thickness / Dielectric:** 1.6 mm FR4
- **Min Track Width / Clearance:** 0.2 mm / 0.2 mm

## Hardware Overview

| Reference | Label / Type | Footprint | Notes |
| --- | --- | --- | --- |
| `J5` | `DRV8833` | `PinHeader_1x10_P2.54mm_Vertical` | 10-pin header for DRV8833 module |
| `J4` | `PWR_IN` | `PinHeader_1x02_P2.54mm_Vertical` | 2-pin power input header |
| `J2` | `MOTOR_A` | `PinHeader_1x02_P2.54mm_Vertical` | Motor A output header |
| `J3` | `MOTOR_B` | `PinHeader_1x02_P2.54mm_Vertical` | Motor B output header |
| `D1`, `D2`, `D5`, `D6` | `D` | `D_DO-41_SOD81_P10.16mm_Horizontal` | Flyback / clamp diodes |
| `D3`, `D4` | `LED` | `LED_0805_2012Metric` | Indicator LEDs |
| `R1`, `R2` | `R` | `R_0805_2012Metric` | Current-limiting resistors for `D3` / `D4` |
| `C1` | `C` | `C_0805_2012Metric` | Decoupling capacitor |

## Repository Contents

- **KiCad Project & Design Files:**
  - `MotorPilotPro.kicad_pro` — KiCad project settings and design rules
  - `MotorPilotPro.kicad_sch` — Schematic
  - `MotorPilotPro.kicad_pcb` — PCB layout
- **Fabrication Files (Gerber & Excellon Drill):**
  - `MotorPilotPro-F_Cu.gbr`, `MotorPilotPro-B_Cu.gbr` — Top & bottom copper
  - `MotorPilotPro-F_Mask.gbr`, `MotorPilotPro-B_Mask.gbr` — Top & bottom solder mask
  - `MotorPilotPro-F_Silkscreen.gbr`, `MotorPilotPro-B_Silkscreen.gbr` — Top & bottom silkscreen
  - `MotorPilotPro-Edge_Cuts.gbr` — Board outline
  - `MotorPilotPro-PTH.drl`, `MotorPilotPro-NPTH.drl` — Plated and non-plated drill files
  - `MotorPilotPro-job.gbrjob` — Gerber job specification
- **Preview:**
  - `MotorPilotPro.png` — 3D board render
