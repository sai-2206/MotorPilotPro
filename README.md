# MotorPilotPro

**MotorPilotPro** is a 2-layer KiCad 10.0 dual-DC-motor driver carrier PCB built around a 10-pin **DRV8833** header interface (`J5`), with dedicated 2-pin motor output headers (`MOTOR_A`, `MOTOR_B`), a power input header (`PWR_IN`), four through-hole flyback/clamp diodes (`D1`, `D2`, `D5`, `D6`), power decoupling (`C1`), and dual SMD status LEDs (`D3`, `D4`).

![MotorPilotPro 3D Render](MotorPilotPro.png)

---

## Table of Contents

- [Board & Fabrication Specifications](#board--fabrication-specifications)
- [Circuit Architecture & Net Mapping](#circuit-architecture--net-mapping)
- [Bill of Materials (BOM) Overview](#bill-of-materials-bom-overview)
- [Repository Structure](#repository-structure)
- [Manufacturing & Ordering Guide](#manufacturing--ordering-guide)
- [Opening & Editing in KiCad](#opening--editing-in-kicad)
- [Current Design Notes](#current-design-notes)
- [License](#license)

---

## Board & Fabrication Specifications

| Parameter | Value |
| --- | --- |
| **CAD Tool** | KiCad 10.0 (`eeschema` / `pcbnew` 10.0.5) |
| **Board Dimensions** | 65.55 mm × 55.55 mm |
| **Layer Count** | 2 layers (`F.Cu` top signal, `B.Cu` bottom ground pour) |
| **Board Thickness** | 1.6 mm |
| **Dielectric** | FR4 |
| **Minimum Track Width** | 0.2 mm |
| **Minimum Clearance** | 0.2 mm (pad-to-pad, pad-to-track, track-to-track) |
| **Copper Zone Clearance** | 0.5 mm (`B.Cu` `GND` pour, 0.25 mm min width, 0.5 mm thermal gap) |
| **Routing Stats** | 111 track segments, 0 vias, 1 filled `GND` zone on `B.Cu` |
| **Solder Mask** | Top & Bottom (`F.Mask`, `B.Mask`), tented vias |
| **Silkscreen** | Top & Bottom (`F.Silkscreen`, `B.Silkscreen`) |

---

## Circuit Architecture & Net Mapping

### Power & Status Indicators
- **`J4` (`PWR_IN`)** — 2-pin 2.54 mm vertical header supplying input power (`Pin 1` -> `Net-(J4-Pin_1)`, `Pin 2` -> `Net-(J4-Pin_2)`) into `J5`.
- **`C1`** — 0805 SMD decoupling capacitor connected between `Net-(J4-Pin_1)` and `GND`.
- **`R1` + `D3` and `R2` + `D4`** — Two parallel 0805 indicator LED branches connected from `Net-(J4-Pin_1)` through `R1`/`R2` to `D3`/`D4` cathodes at `GND`.

### Driver Interface (`J5` — `DRV8833`)
10-pin 2.54 mm vertical pin header (`PinHeader_1x10_P2.54mm_Vertical`):

| Pin | Net | Connected To |
| --- | --- | --- |
| `1` | `Net-(J4-Pin_1)` | `J4` Pin 1, `C1` Pin 1, `R1` Pin 2, `R2` Pin 2 |
| `2` | `Net-(J4-Pin_2)` | `J4` Pin 2 |
| `3`–`6` | *(unconnected)* | Reserved / logic control pins (not routed on this carrier) |
| `7` | `Net-(D1-K)` | `J2` (`MOTOR_A`) Pin 1, `D1` cathode |
| `8` | `Net-(D2-K)` | `J2` (`MOTOR_A`) Pin 2, `D2` cathode |
| `9` | `Net-(D5-K)` | `J3` (`MOTOR_B`) Pin 1, `D5` cathode |
| `10` | `Net-(D6-K)` | `J3` (`MOTOR_B`) Pin 2, `D6` cathode |

### Motor Outputs & Flyback Protection
- **`J2` (`MOTOR_A`)** — 2-pin 2.54 mm header wired to `J5` Pins 7 & 8, with DO-41 diodes `D1` and `D2` clamping each output line to `GND`.
- **`J3` (`MOTOR_B`)** — 2-pin 2.54 mm header wired to `J5` Pins 9 & 10, with DO-41 diodes `D5` and `D6` clamping each output line to `GND`.

---

## Bill of Materials (BOM) Overview

| Designator | Qty | Schematic Value | Footprint | Role |
| --- | --- | --- | --- | --- |
| `J5` | 1 | `DRV8833` | `Connector_PinHeader_2.54mm:PinHeader_1x10_P2.54mm_Vertical` | DRV8833 module header |
| `J2`, `J3`, `J4` | 3 | `MOTOR_A`, `MOTOR_B`, `PWR_IN` | `Connector_PinHeader_2.54mm:PinHeader_1x02_P2.54mm_Vertical` | Motor & power headers |
| `D1`, `D2`, `D5`, `D6` | 4 | `D` *(assign part)* | `Diode_THT:D_DO-41_SOD81_P10.16mm_Horizontal` | Flyback / clamp diodes |
| `D3`, `D4` | 2 | `LED` *(assign part)* | `LED_SMD:LED_0805_2012Metric` | Status indicator LEDs |
| `R1`, `R2` | 2 | `R` *(assign value)* | `Resistor_SMD:R_0805_2012Metric` | LED current-limiting resistors |
| `C1` | 1 | `C` *(assign value)* | `Capacitor_SMD:C_0805_2012Metric` | Supply decoupling capacitor |

---

## Repository Structure

```text
MotorPilotPro/
├── MotorPilotPro.kicad_pro          # KiCad project settings, ERC/DRC rules, netclasses
├── MotorPilotPro.kicad_sch          # Schematic source
├── MotorPilotPro.kicad_pcb          # PCB layout source
├── MotorPilotPro.png                # 3D board render
├── MotorPilotPro-F_Cu.gbr           # Front copper Gerber
├── MotorPilotPro-B_Cu.gbr           # Back copper Gerber
├── MotorPilotPro-F_Mask.gbr         # Front solder mask Gerber
├── MotorPilotPro-B_Mask.gbr         # Back solder mask Gerber
├── MotorPilotPro-F_Silkscreen.gbr   # Front silkscreen Gerber
├── MotorPilotPro-B_Silkscreen.gbr   # Back silkscreen Gerber
├── MotorPilotPro-Edge_Cuts.gbr      # Board outline Gerber
├── MotorPilotPro-PTH.drl            # Plated through-hole Excellon drill file
├── MotorPilotPro-NPTH.drl           # Non-plated through-hole Excellon drill file
├── MotorPilotPro-job.gbrjob         # Gerber job metadata (stackup & design rules)
├── .gitignore                       # Excludes KiCad .history/, backups, and .kicad_prl
├── LICENSE                          # MIT License
└── README.md                        # Project documentation
```

---

## Manufacturing & Ordering Guide

To fabricate the bare PCB with a board house (e.g., JLCPCB, PCBWay, OSH Park):

1. Package the following 10 manufacturing files into a `.zip` archive:
   - `MotorPilotPro-F_Cu.gbr`, `MotorPilotPro-B_Cu.gbr`
   - `MotorPilotPro-F_Mask.gbr`, `MotorPilotPro-B_Mask.gbr`
   - `MotorPilotPro-F_Silkscreen.gbr`, `MotorPilotPro-B_Silkscreen.gbr`
   - `MotorPilotPro-Edge_Cuts.gbr`
   - `MotorPilotPro-PTH.drl`, `MotorPilotPro-NPTH.drl`
   - `MotorPilotPro-job.gbrjob`
2. Select **2 layers**, **1.6 mm thickness**, and **FR4**.

> **Note:** Solder paste Gerbers (`F_Paste`), pick-and-place (`.pos`), and a CSV BOM are not yet exported in this repository. Generate them from KiCad if ordering SMT assembly for the 0805 parts (`R1`, `R2`, `C1`, `D3`, `D4`).

---

## Opening & Editing in KiCad

1. Install **KiCad 10.0** (or newer).
2. Clone the repository:
   ```bash
   git clone https://github.com/sai-2206/MotorPilotPro.git
   ```
3. Open `MotorPilotPro.kicad_pro` in KiCad. All schematic symbols and PCB footprints use standard KiCad 10 libraries (`Device`, `Connector_Generic`, `power`, `Diode_THT`, `Resistor_SMD`, `Capacitor_SMD`, `LED_SMD`, `Connector_PinHeader_2.54mm`).

---

## Current Design Notes

- **Placeholder Component Values:** `R1`/`R2`, `C1`, `D1`/`D2`/`D5`/`D6`, and `D3`/`D4` currently retain generic schematic values (`R`, `C`, `D`, `LED`). Select component ratings appropriate for your supply voltage and motor current (for example, `1N4007` or `1N5819` diodes for `D1`/`D2`/`D5`/`D6`, a decoupling capacitor rated above your supply voltage for `C1`, and resistor values sized for your LED forward current).
- **Gerber Timestamp:** The current Gerber/drill files were exported just prior to the final `MotorPilotPro.kicad_pcb` save; run DRC and re-export Gerbers in KiCad if you make layout changes or set a board revision number.

---

## License

This project is licensed under the **MIT License** — see [LICENSE](LICENSE) for details.
