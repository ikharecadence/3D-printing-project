# End-to-End Additive Manufacturing & Rapid Prototyping: Planetary Gear System
**Hardware & Software:** Elegoo Neptune 4 Max | UltiMaker Cura 5.10.1 | SolidWorks / CAD  
**Domain:** Design for Additive Manufacturing (DfAM), G-Code Generation & Slicing Optimization  
**Timeline:** August 2025 – September 2025 (MIT-WPU, Pune)

---

## Overview
An end-to-end additive manufacturing and rapid prototyping project covering 3D CAD modeling, G-code generation, slicing parameter and trade off analysis, and physical FDM fabrication of a **5-component Planetary Gear Assembly** (Sun Gear, 3 Planet Gears, and Ring Gear).

---

## Project Chapters (Included in PDF)

### Chapter 1: The G-Code Generation
- Converted 3D CAD geometry of the **Sun Gear** (`13.61 × 13.61 × 50 mm`) into **Marlin-flavor G-code** via UltiMaker Cura 5.10.1 for the **Elegoo Neptune 4 Max**.
- Analyzed start/end G-code sequences, extrusion parameters (`0.672 m` filament), nozzle/bed thermal cycles (`210°C` / `60°C`), and layer-by-layer toolpaths.

### Chapter 2: Virtual Slicing & Simulation
- Executed full pre-print simulations (25%, 50%, 75%, and 100% layer previews across 250 layers) to validate:
1. Gear tooth tolerances
2. Wall thickness (`6.84 mm`), and
3. Overhangs, before physical fabrication.

### Chapter 3: Parameter Analysis (Print-Time vs. Quality Trade-Off)
Conducted a controlled comparative study on the Sun Gear to evaluate how aggressive slicing changes impact cycle time versus structural strength and Z-axis surface finish:

| Parameter | Baseline Slice | Optimized Slice | Engineering Impact |
| :--- | :--- | :--- | :--- |
| **Layer Height** | `0.2 mm` | `0.4 mm` | Halves vertical layer count; trades surface smoothness for speed |
| **Wall Line Count** | `2` | `1` | Reduces shell strength & dimensional rigidity |
| **Top / Bottom Layers** | `4 / 4` | `2 / 2` | Cuts solid skin time; exposes 15% Grid infill pattern |
| **Print Speed / Material** | `250 mm/s` (PLA) | `250 mm/s` (PLA) | Held constant to isolate geometry slicing effects |
| **Total Print Time** | **20 mins** | **9 mins** | **55% faster cycle time** (ideal for rapid visual prototypes) |

### Final Chapter: Full Planetary Gear Assembly
Modeled, sliced, printed, and physically assembled all **5 meshing components** into a functional planetary gear train in **1 hour 14 minutes** total print time:

| Sr. No. | Component | Dimensions (mm) | Qty | Print Time |
| :--- | :--- | :--- | :--- | :--- |
| 1 | **Sun Gear** | `13.61 × 13.61 × 50` | 1 | `23 mins` |
| 2 | **Planet Gear** | `25.84 × 25.84 × 10` | 3 (1 shown in BOM) | `14 mins` |
| 3 | **Ring Gear** | `20.56 × 20.56 × 10` | 1 | `37 mins` |

---

## Repository Contents:
- `Planetary-Gear-Additive-Manufacturing-Study.pdf` — Complete 24-page technical dossier containing 2D engineering drawings, Cura layer simulations, G-code listings, parameter comparison tables, and photos of the assembled 3D-printed gears.
