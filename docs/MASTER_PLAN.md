# Multi-Stage Self-Directed Master Plan
## Project: Two-Stage Industrial Helical Gearbox & Drive Skid (`HRG-15`)
**Governing Specification:** [RFP_Technical_Specification.md](RFP_Technical_Specification.md) (`RFP-HRG-15-2026-R0`)

> **Philosophy of This Plan:** You will not be handed formulas, design choices, or answers. Each stage begins with an explicit **Learning Syllabus** keyed to the **exact editions of the books in your `resources/` folder** (*Shigley 11th Ed. (2020)*, *Ashby & Jones — Engineering Materials 1 (3rd Ed.)*, and *Valinezhad Standards Handbook*) plus international standards and software modules. Each stage then lists the **exact RFP requirements it must satisfy**, the **independent deliverables** you must produce, and the **Self-Verification Gate** you must pass before moving on.

---

## Master Roadmap Overview

```mermaid
flowchart LR
    S0["Stage 0\nRFP Breakdown & Materials"] --> S1["Stage 1\nGears & 3D Forces"]
    S1 --> S2["Stage 2\nShafts, Fatigue & Bearings"]
    S2 --> S3["Stage 3\n3D CAD, GD&T & Fits"]
    S3 --> S4["Stage 4\nThermal, Oil & Vibrations"]
    S4 --> S5["Stage 5\nBolts, Welds, Springs & Control"]
    S5 --> S6["Stage 6\nAnsys FEA & CFD"]
    S6 --> S7["Stage 7\nAbaqus, DFMA & Costing"]
```

| Stage | Core Focus | RFP Clauses Addressed | Primary Tools |
| :---: | :--- | :--- | :--- |
| **0** | RFP Analysis, System Layout & Material Selection | §§1–3, 5, 6 | Git, Markdown/LaTeX |
| **1** | Gear-Train Kinematics, 3D Forces & AGMA/ISO Rating | §§2, 3, 5 ($S_F, S_H$) | Python |
| **2** | Stepped Shafts, Deflection, Fatigue (Miner), Keys & Bearings | §§2, 3, 5 ($n_f, n_y, L_{10h}, R$) | Python, MATLAB |
| **3** | Parametric 3D CAD, GD&T, ISO Fits, BOM & Stack-Up | §§5, 6, 7 (Envelope, Mass, Maintenance) | SolidWorks, Python |
| **4** | Thermal Rating, Splash Oil & Torsional Vibrations | §§2, 4, 5 ($\eta, T_{\text{oil}}, 20\%$ margin) | EES, CoolProp, MATLAB |
| **5** | Bolts, Welds, Springs, Coupling, Backstop Brake & Control | §§3, 4, 5 (Rollback, Skid, Seals) | SolidWorks, Python, MATLAB |
| **6** | 3D Structural/Modal FEA & VOF Oil-Splash / CHT CFD | §§4, 5 (Stiffness, Alignment, Splash) | Ansys Mechanical & Fluent |
| **7** | Nonlinear Abaqus (Forming/Contact/Fracture), DFMA & Costing | §§6, 7, 8 ($25\to 500$/yr, DFMEA) | Abaqus, SolidWorks, Python |

---

## Stage 0 — RFP Deconstruction, Architecture & Material Selection
**RFP Targets:** Understand all constraints in `RFP-HRG-15-2026-R0` (§§1–8) and select justified engineering materials for gears, shafts, cast housing, welded housing, bolts, and springs.

### A. What You Must Learn First
* **Shigley (11th Ed., 2020):**
  * **Ch. 1 (§§1-1 to 1-18):** Design process, standards/codes, uncertainty, design factor vs. safety factor, reliability & probability of failure, and read **§1-18** (*Power Transmission Case Study Specifications*) to see how a gearbox spec is structured.
  * **Ch. 2 (§§2-1 to 2-22):** Mechanical properties, statistical scatter of strength, hardness, impact toughness, **§2-9 Sand Casting**, **§2-13 Hot-Working**, **§2-15 Heat Treatment of Steel**, **§2-16 Alloy Steels**, **§2-18 Casting Materials**, and **§2-22 Materials Selection**.
  * **Appendix A:** Browse material property tables (Tables A-20 to A-24) so you know what data Shigley provides.
* **Ashby & Jones — *Engineering Materials 1* (3rd Ed.):**
  * **Ch. 1:** Engineering materials, property definitions, and selection methodology.
  * **Ch. 2:** Material price and availability (critical for your Stage 7 costing!).
  * **Ch. 3 & Ch. 7 (§§7.2–7.3):** Elastic moduli and modulus-limited design (**minimum weight** and **minimum cost for given stiffness** — directly governs your housing and shaft material choices!).
  * **Ch. 8 & Ch. 10:** Yield strength, tensile strength, hardness testing, and strengthening mechanisms in metals.
  * **Ch. 13–14 & Ch. 16:** Toughness, avoiding brittle failure, and **Weibull statistics for brittle materials** (relevant to grey cast iron housings).
  * **Ch. 30:** Design with materials (systematic selection workflow).
* **Valinezhad Standards Handbook:**
  * Locate the steel designation cross-reference tables (DIN / EN / AISI equivalents for case-hardening steels, alloy shaft steels, grey cast iron, and structural steels).
* **Material Properties You Must Research & Tabulate:**
  * *Gears (case-hardening steels):* Core $S_y, S_{ut}$, surface HRC after carburizing, effective case depth, AGMA contact/bending endurance.
  * *Shafts (through-hardening alloy steels):* $E, G, S_y, S_{ut}$, ductility, machinability, notch sensitivity.
  * *Housings (Cast Grey Iron vs. Welded Structural Steel):* $E$, tensile vs. compressive strength, **vibration damping capacity**, castability vs. weldability, and price/kg (from Ashby Ch. 2).

### B. Exact Deliverables Needed for Stage 0
1. **RFP Engineering Summary Sheet (`docs/Stage0_RFP_Analysis.md`):** Convert the RFP into your working design inputs: calculate nominal input/output torques, peak 200% jam torque, $1.15\times$ reverse rollback torque, and total required load cycles over $20{,}000\text{ hr}$ for each of the 3 duty-cycle regimes (75% / 100% / 125%).
2. **Formal Material Selection Report (`docs/Stage0_Material_Selection.md`):** Using Ashby’s stiffness/strength/cost indices and Shigley Ch. 2, screen at least 3 candidate materials each for **(a) gears**, **(b) shafts**, **(c) cast housing**, and **(d) welded housing**, and lock in your chosen materials with full property tables + heat-treatment specs.
3. **Preliminary Conceptual Layout Sketch:** A hand-drawn or schematic 2D top-view layout of the 3 parallel shafts, 4 helical gears, bearing locations, split-housing envelope ($\le 650\times 450\times 500\text{ mm}$), input coupling, and backstop/brake location.

### C. Self-Verification Gate
* Did you verify that your chosen gear & shaft steels are commercially available in standard DIN/AISI grades (cross-checked in Valinezhad)?
* Did you quantitatively explain *why* grey cast iron vs. welded steel behaves differently in stiffness, damping, and brittle/ductile failure?

---

## Stage 1 — Gear-Train Kinematics, 3D Forces & AGMA/ISO Gear Rating
**RFP Targets:** $P_{\text{nom}} = 15\text{ kW}$ at $1450\text{ rpm}$, $i_{\text{total}} = 14.0 \pm 3\%$ ($13.58\text{--}14.42$), $L_{10h} \ge 20{,}000\text{ hr}$, $R \ge 99\%$, $S_F \ge 1.50$, $S_H \ge 1.25$, 4-regime duty cycle (75%/100%/125% + 200% jam), envelope $\le 650\times 450\times 500\text{ mm}$.

### A. What You Must Learn First
* **Shigley (11th Ed., 2020):**
  * **Ch. 13 (Full Chapter):** Involute gear geometry, contact ratio, interference & undercutting, spur & helical gear relations, gear trains, and **3D helical gear force analysis** ($W_t, W_r, W_a$).
  * **Ch. 14 (Full Chapter):** AGMA bending & pitting equations, geometry factors ($J, I$), dynamic factor ($K_v$), overload factor ($K_o$ for moderate shock), size/load-distribution/rim-thickness factors ($K_s, K_m, K_B$), stress-cycle factors ($Y_N, Z_N$ for $20{,}000\text{ hr}$), reliability factor ($K_R$ for $R \ge 99\%$), and temperature factor ($K_T$ for $T_{\text{oil}} \le 85\,^\circ\text{C}$).
  * **Ch. 18 (§§18-1 to 18-4):** Read how a 2-stage power-transmission case study splits ratios and iterates gear geometry (use as conceptual reference only—do not copy numbers!).
* **Valinezhad Handbook & Standards:**
  * **ISO 54 / DIN 780** standard metric modules; **ANSI/AGMA 2001-D04** (or **ISO 6336**) gear quality classes ($Q_v$ / ISO 1328).
* **Software Modules to Master:**
  * **Python:** `numpy`, `scipy`, `matplotlib`, modular functions, exporting summary tables to CSV/Markdown.

### B. Exact Deliverables Needed for Stage 1
1. **Gear-Train Ratio & Geometry Script (`calculations/python/stage1_gear_sizing.py`):** Split $i_{\text{total}}$ into $i_1$ and $i_2$, enforce standard metric modules, prevent undercutting, enforce hunting-tooth ratios, choose helix angles and LH/RH hands (check axial-thrust cancellation on the intermediate shaft!), and verify total gear-train dimensions fit inside the RFP housing envelope.
2. **AGMA Bending, Pitting & Peak-Jam Solver (`calculations/python/stage1_agma_rating.py`):** Compute $S_F$ and $S_H$ for all 4 gears across the RFP duty cycle (evaluating equivalent load / Miner damage for 75%/100%/125% regimes!) and verify static tooth bending survival under the **200% peak jam overload**.
3. **Manual Verification Sheet (`docs/Stage1_Hand_Check.md`):** One full hand calculation of Stage 1 pinion to verify your Python solver.

### C. Self-Verification Gate
* Does $13.58 \le i_1 \cdot i_2 \le 14.42$, and do all 4 gears achieve $S_F \ge 1.50$ and $S_H \ge 1.25$ at $R \ge 99\%$ over $20{,}000\text{ hr}$?
* Do the helix hands on the intermediate shaft **reduce** net axial thrust rather than add it?

### D. LinkedIn Milestone
* *Post #1:* Python AGMA sizing workflow + trade-off plot of center distance and $S_F/S_H$ vs. module and helix angle.

---

## Stage 2 — Stepped Shafts, 3D Deflection, Fatigue (Miner), Keys & Rolling Bearings
**RFP Targets:** $n_f \ge 1.80$ (fatigue across 75%/100%/125% duty), $n_y \ge 1.50$ (200% jam), $L_{10h} \ge 20{,}000\text{ hr}$ at $R \ge 99\%$, bearing & gear-mesh slope within catalog/AGMA limits.

### A. What You Must Learn First
* **Shigley (11th Ed., 2020):**
  * **Ch. 3 (§§3-1 to 3-16, 3-19):** 3D FBD, shear/bending/torsion/axial stress, stress concentration ($K_t$), **§3-16 Press and Shrink Fits** (for gear hubs).
  * **Ch. 4 (§§4-1 to 4-8):** Beam deflection, singularity functions, Castigliano’s theorem.
  * **Ch. 5 (§§5-1 to 5-11):** Distortion-Energy (von Mises) for ductile shafts/keys; Modified Mohr for brittle cast housing.
  * **Ch. 6 (§§6-1 to 6-19):** S–N curves, Marin factors ($k_a\dots k_e$), notch sensitivity ($q, K_f$), Goodman/ASME-Elliptic, and **§6-17 Cumulative Fatigue Damage (Miner’s Rule)**—mandatory for the RFP's 3-regime load spectrum!
  * **Ch. 7 (§§7-1 to 7-8):** Shaft layout, shoulders, fillets, **§7-4 Design for Stress**, **§7-5 Deflection**, **§7-6 Critical Speeds (Rayleigh & Dunkerley)**, **§7-7 Keys, Pins & Retaining Rings**, **§7-8 Limits and Fits**.
  * **Ch. 11 (§§11-1 to 11-10):** Bearing life, **§11-4 Weibull Reliability ($R \ge 99\%$)**, **§11-6 Combined Radial & Thrust Load**, **§11-7 Variable Loading** (for the 75%/100%/125% spectrum!), and **§11-9 Tapered Roller Bearings** (X vs. O mounting & induced thrust).
  * **Ch. 18 (§§18-5 to 18-8):** Conceptual workflow for shaft layout, deflection, and bearing iteration.
* **Ashby & Jones (*Engineering Materials 1*, 3rd Ed.):**
  * **Ch. 17 & Ch. 18 (§§18.1–18.6):** Fatigue mechanisms, stress concentrations, and surface fatigue improvement techniques (carburizing, induction hardening, fillet rolling).
* **Valinezhad Handbook & Standards:**
  * **DIN 6885** (parallel keys & keyways), **DIN 471/472** (circlips), **ISO 281** (bearing life), and real **SKF/FAG** bearing catalog dimensions ($d, D, B, C, C_0$, shoulder heights, misalignment limits).
* **Software Modules to Master:**
  * **Python:** `scipy.integrate` (numerical integration of $M/EI$ for stepped shafts), `scipy.stats` (Monte Carlo reliability simulation).
  * **MATLAB (Cross-check):** Matrix beam-element stiffness solver for stepped-shaft deflection & Rayleigh critical speed.

### B. Exact Deliverables Needed for Stage 2
1. **3D Stepped-Shaft Solver (`calculations/python/stage2_shaft_analysis.py`):** For all 3 shafts, generate XY & XZ shear/bending/torque/axial diagrams, stepped-shaft slope & deflection plots, and critical speeds ($\ge 20\%$ above operating speed!).
2. **Fatigue (Miner’s Rule), Static Peak & Monte Carlo Report:** Verify every critical shoulder, keyway, and circlip groove meets $n_f \ge 1.80$ (across the 3-regime spectrum), $n_y \ge 1.50$ (at 200% jam), and run a Monte Carlo simulation proving $R \ge 99\%$ under strength/load scatter.
3. **Bearing & Shaft Hardware Selection Sheet:** Exact SKF/FAG part numbers, variable-load $L_{10a}$ ($R \ge 99\%$, $\ge 20{,}000\text{ hr}$) including axial thrust, DIN 6885 key shear/crushing at 200% jam, and DIN 471/472 retaining rings.

### C. Self-Verification Gate
* Are shaft slopes at every bearing seat and gear mesh within SKF/AGMA limits?
* Do all stepped shoulders satisfy minimum bearing-catalog abutment heights and fillet clearances?

### D. LinkedIn Milestone
* *Post #2:* 3D stepped-shaft bending/deflection plots + Monte Carlo fatigue-reliability distribution.

---

## Stage 3 — Parametric 3D CAD, GD&T, ISO Fits, BOM & Tolerance Stack-Up
**RFP Targets:** Horizontally split housing ($\le 650\times 450\times 500\text{ mm}$, dry mass $\le 180\text{ kg}$), zero oil leakage, maintenance features (inspection cover, sight glass, magnetic drain plug, breather, $2\times$ lifting lugs, **2 hardened locating dowel pins**), ASME Y14.5 / ISO 1101 GD&T, ISO 286 fits.

### A. What You Must Learn First
* **Shigley (11th Ed., 2020):**
  * **Ch. 20 (§§20-1 to 20-8):** Geometric Dimensioning and Tolerancing (Datums A–B–C, Feature Control Frames, MMC/LMC, Runout, Perpendicularity, Flatness, True Position, and GD&T in 3D CAD).
  * **Ch. 7 (§7-8) & Appendix A (Table A-11 to A-14):** ISO Limits and Fits (`H7/k6`, `H7/g6`, `H7/p6`, `H7/m6`).
* **Valinezhad Handbook & Standards:**
  * **ISO 286** tolerance tables (shaft/hole deviations), **ISO 1302** surface roughness ($R_a$ values for bearing journals, oil-seal running tracks, gear flanks, split-line faces), and standard oil-seal & dowel-pin dimensions.
* **Software Modules to Master:**
  * **SolidWorks:** Global variables & equations, top-down assemblies, Interference Detection & Clearance Verification, Exploded/Section views, **BOM with Make-vs-Buy properties**, and multi-sheet 2D Drawings with GD&T, ISO Fits, and Surface Finish callouts.
  * **Python:** 1D Worst-Case, RSS, and Monte Carlo axial tolerance stack-up script.

### B. Exact Deliverables Needed for Stage 3
1. **Complete Parametric SolidWorks Assembly (`cad/`):** All 3 shafts, 4 helical gears, imported SKF/FAG bearings, DIN keys, circlips, Viton radial oil lip seals, bearing end caps, shims/gaskets, horizontally split ribbed housing (upper + lower), 2 dowel pins, inspection cover, sight glass, magnetic drain plug, breather port, and lifting lugs.
2. **Mass, Envelope & BOM Report:** Verify dry mass $\le 180\text{ kg}$, envelope $\le 650\times 450\times 500\text{ mm}$, zero interferences, and export an indented Make-vs-Buy BOM.
3. **2D Production Shop Drawings (PDF):** Full GD&T + ISO fits + $R_a$ drawings for **(a) Intermediate Shaft**, **(b) Stage 2 Gear**, and **(c) Lower Housing**.
4. **Axial Tolerance Stack-Up (`calculations/python/stage3_tolerance_stackup.py`):** Prove bearing axial endplay/preload stays within SKF catalog limits across worst-case & RSS tolerances.

### C. Self-Verification Gate
* Can the gearbox be physically assembled and disassembled without interference?
* Are datums on the housing and shaft drawings tied directly to functional bearing axes and the split-line sealing plane?

### D. LinkedIn Milestone
* *Post #3:* Photorealistic SolidWorks cutaway + exploded render alongside one 2D GD&T shop drawing.

---

## Stage 4 — Thermal Rating, Splash Lubrication & Torsional Vibrations
**RFP Targets:** Overall efficiency $\ge 94\%$, $T_{\text{amb}} = -10\text{ to }+45\,^\circ\text{C}$, $v_{\text{air}} \approx 0.5\text{ m/s}$, steady-state $T_{\text{oil}} \le 85\,^\circ\text{C}$ at $45\,^\circ\text{C}$ ambient, $\ge 20\%$ frequency separation margin from $1\times, 2\times$ shaft speeds & $f_{m1}, f_{m2}$, ISO 20816-3 Zone A/B.

### A. What You Must Learn First
* **Shigley (11th Ed., 2020):**
  * **Ch. 12 (Full Chapter):** Viscosity vs. temperature, lubrication regimes, Petroff’s equation, Raimondi–Boyd charts, oil-film thickness.
* **Ashby & Jones (*Engineering Materials 1*, 3rd Ed.):**
  * **Ch. 28 & Ch. 29:** Friction, wear, lubrication regimes, and bearing surface materials.
* **Heat Transfer, Thermo & Vibrations References:**
  * *Incropera & DeWitt*: **Ch. 3** (thermal resistance networks & **fins**), **Ch. 7 & 9** (forced/natural convection), **Ch. 12–13** (radiation).
  * *Çengel*: Steady-state & transient lumped thermal energy balance.
  * *S.S. Rao (Mechanical Vibrations)*: **Ch. 4–6** (multi-DOF torsional eigenvalue problems, inertia reflection, time-varying mesh stiffness, Campbell diagrams).
* **Standards:** **ISO/TR 14179-1/2** (gearbox power losses & thermal rating), **ISO 3448** (ISO VG gear oils), **ISO 20816-3** (vibration severity).
* **Software Modules to Master:**
  * **EES:** Implicit nonlinear equation sets, unit checks, Parametric Tables, Plot Windows.
  * **CoolProp:** `PropsSI` in Python/EES for air & coolant properties + ASTM D341 oil viscosity–temperature correlation.
  * **MATLAB:** `eig()`, `ode45()`, `fft()`, Campbell diagram plotting.

### B. Exact Deliverables Needed for Stage 4
1. **Thermal Rating & Fin-Sizing Model (`calculations/ees_coolprop/`):** Compute mesh, bearing, seal, and oil-churning losses (verify overall $\eta \ge 94\%$); solve steady-state $T_{\text{oil}}$ at $T_{\text{amb}} = 45\,^\circ\text{C}$ and size housing cooling fins (or justify forced fan/cooler if passive fins cannot hold $\le 85\,^\circ\text{C}$).
2. **Oil Selection & Cold-Start Check (`Python` + `CoolProp`):** Select ISO VG gear oil grade; check viscosity at both $-10\,^\circ\text{C}$ (cold start) and $+85\,^\circ\text{C}$ (hot running).
3. **Multi-DOF Torsional & Mesh Vibration Model (`calculations/matlab/`):** Solve natural frequencies & mode shapes, generate a **Campbell Diagram** proving $\ge 20\%$ separation margin, and simulate transient 200% startup-jam torque response.

### C. Self-Verification Gate
* Is $\eta \ge 94\%$ and $T_{\text{oil}} \le 85\,^\circ\text{C}$ at $45\,^\circ\text{C}$ ambient?
* Are all torsional natural frequencies at least $20\%$ away from $1\times, 2\times$ shaft speeds and both gear-mesh frequencies?

### D. LinkedIn Milestone
* *Post #4:* EES thermal-balance parametric curve ($T_{\text{oil}}$ vs. fin area & ambient temp) + MATLAB Campbell diagram.

---

## Stage 5 — Bolts, Welds, Springs, Coupling, Backstop Brake & Control
**RFP Targets:** Zero bolted-joint separation at 200% jam ($n_f \ge 1.50$), welded skid & welded housing ($n_y \ge 2.00$ at 200% jam), breather valve spring ($0.05\text{--}0.15\text{ bar}$), anti-vibration skid springs, input flexible coupling, **backstop/holding brake** for $1.15\times T_{\text{out,nom}}$ reverse rollback, and drive control/fault diagnostics.

### A. What You Must Learn First
* **Shigley (11th Ed., 2020):**
  * **Ch. 8 (§§8-1 to 8-12):** Thread standards, $k_b$ & $k_m$, torque-to-preload, **§8-10 Gasketed Joints**, **§8-11 Fatigue of Tension Joints**, **§8-12 Eccentric Shear**.
  * **Ch. 9 (§§9-1 to 9-9):** **§9-1 Welding Symbols**, fillet/butt throat stresses under torsion & bending, static & fatigue weld strength, **§9-9 Adhesive Bonding** (thread-lockers/sealants).
  * **Ch. 10 (§§10-1 to 10-10):** Helical compression springs (Wahl factor, buckling stability, surge frequency, fatigue).
  * **Ch. 16 (Full Chapter):** Flexible couplings, friction brakes/clutches, energy dissipation during arrest.
* **Ashby & Jones (*Engineering Materials 1*, 3rd Ed.):**
  * **Ch. 12 (§12.2 Materials for Springs)** and **Ch. 18 (§18.5 Fatigue Data for Welded Joints)**.
* **Control & Measurements References:** *Ogata* (PID control & motor-load plant modeling) and *Figliola & Beasley* (accelerometers, Nyquist sampling, FFT/envelope filtering).
* **Valinezhad Handbook & Standards:** **ISO 898-1** (Class 8.8/10.9 bolts), **VDI 2230**, **AWS D1.1 / ISO 2553** (weld symbols).
* **Software Modules to Master:**
  * **SolidWorks Weldments:** Structural steel profiles, gussets, weld beads, cut lists.
  * **MATLAB/Simulink:** Motor–gearbox–conveyor PID speed controller + Signal Processing Toolbox (FFT/envelope spectrum).

### B. Exact Deliverables Needed for Stage 5
1. **Bolted Joint Calculator (`Python`):** Split-housing flange bolts (with gasket stiffness), bearing end-cap bolts (axial thrust), and skid anchor bolts (eccentric shear + overturning)—zero separation at 200% jam.
2. **Welded Steel Drive Skid & Welded Housing Variant (`SolidWorks Weldments` + `Python`):** Complete weld-group stress analysis ($n_y \ge 2.00$) with AWS/ISO weld callouts on 2D drawings.
3. **Springs, Flexible Coupling & Backstop Brake (`Python` + `SolidWorks`):** Size breather relief-valve spring ($0.05\text{--}0.15\text{ bar}$), skid anti-vibration coil springs, input flexible coupling, and output backstop/holding brake ($1.15\times T_{\text{out,nom}}$ rollback).
4. **Drive Control & Fault-Diagnosis Simulator (`MATLAB/Simulink`):** PID speed controller under a 50% conveyor load step + synthetic accelerometer script detecting a chipped gear tooth via FFT/envelope analysis.

### C. Self-Verification Gate
* Does the backstop/brake arrest and hold $1.15\times T_{\text{out,nom}}$ without overheating or slipping?
* Do all bolted joints stay sealed (zero separation) under 200% peak jam load?

### D. LinkedIn Milestone
* *Post #5:* Welded drive-skid CAD + Simulink load-step response & FFT chipped-tooth fault detection plot.

---

## Stage 6 — 3D Multiphysics Verification (Ansys Mechanical & Fluent)
**RFP Targets:** Verify housing stiffness & bearing-bore alignment under nominal/peak load, verify 3D coupled modal frequencies, prove splash oil reaches upper mesh & bearings, and validate housing thermal rating against Stage 4 EES.

### A. What You Must Learn First
* **Shigley (11th Ed., 2020):**
  * **Ch. 19 (§§19-1 to 19-10):** Finite-Element Analysis fundamentals (element types, mesh generation, boundary conditions, load application, thermal stresses, buckling, vibration analysis).
* **FEM & CFD References:** *Logan* (mesh convergence, contact formulations, stress singularities) and *Versteeg & Malalasekera* ($k\text{-}\omega$ SST, wall $y^+$, **VOF multiphase**, **Conjugate Heat Transfer**, MRF/Sliding Mesh).
* **Software Modules to Master:**
  * **Ansys SpaceClaim:** Defeaturing & internal fluid-volume extraction.
  * **Ansys Mechanical:** Mesh convergence, Bearing Loads, Bolt Pretension, Frictional Contact, Static Structural, Modal, and Steady-State Thermal–Structural Coupling.
  * **Ansys Fluent:** Multiphase **VOF** (air + ISO VG oil), Sliding Mesh/MRF for rotating gears, and finned-housing CHT.

### B. Exact Deliverables Needed for Stage 6
1. **Mesh-Convergence Report:** Peak stress & deflection change $<2\%$ across 3 mesh levels.
2. **Housing Stiffness, Bolt Preload & Shaft Alignment FEA (`Ansys Mechanical`):** Check bearing-bore relative deflections against AGMA alignment limits; log any **Rev A $\to$ Rev B** rib/wall redesign in `CHANGELOG.md`.
3. **3D Coupled Modal & Thermal-Structural FEA (`Ansys Mechanical`):** Compare 3D modes against Stage 4 MATLAB and check thermal expansion effects at $85\,^\circ\text{C}$.
4. **Oil-Splash VOF & Finned-Housing CHT (`Ansys Fluent`):** Visually prove oil reaches the upper gear mesh & bearings; validate surface temperatures against Stage 4 EES.

### C. Self-Verification Gate
* Produce a **Verification & Validation (V&V) Matrix** comparing Analytical (Stages 1–5) vs. Ansys results; explain or resolve every discrepancy $>10\%$.

### D. LinkedIn Milestone
* *Post #6:* Analytical-vs-Ansys V&V Table, Rev A $\to$ Rev B housing rib redesign, and Fluent oil-splash animation.

---

## Stage 7 — Nonlinear Solid Mechanics, Manufacturing Simulation, DFMA & Production Economics
**RFP Targets:** Pilot batch $25\text{ units/year}$ scaling to $500\text{ units/year}$; Cast Grey Iron vs. Welded Steel housing break-even study; shop-floor routing sheets; DFMEA; final employer-ready dossier.

### A. What You Must Learn First
* **Ashby & Jones (*Engineering Materials 1*, 3rd Ed.):**
  * **Ch. 11 & Ch. 12 (§12.4):** Continuum plasticity & large-strain metal forming.
  * **Ch. 13–14 & Ch. 17:** Fracture toughness ($K_{Ic}$) and fatigue crack propagation (Paris Law).
* **Manufacturing, Plasticity, Fracture & Economy References:**
  * *Kalpakjian & Schmid*: Closed-die forging, sand casting, gear hobbing/grinding, heat treatment, DFMA.
  * *Dieter / Hosford*: Yield criteria, strain hardening, Johnson-Cook plasticity & damage, residual stresses.
  * *Anderson*: LEFM, Paris Law, XFEM basics.
  * *Blank & Tarquin*: Fixed vs. variable costs, tooling amortization, break-even analysis.
* **Software Modules to Master:**
  * **Abaqus/CAE (Standard & Explicit):** Finite-sliding nonlinear contact, elasto-plasticity, mass scaling & energy-balance verification, XFEM, and coupled temp-displacement.
  * **Python:** Parametric production cost & break-even script.

### B. Exact Deliverables Needed for Stage 7
1. **Two Nonlinear Abaqus Studies (`fea_cfd/abaqus/`):** Choose at least two:
   * *Option A:* 3D nonlinear helical tooth-pair contact (compare vs. Stage 1 AGMA Hertzian stress) + **XFEM tooth-root fatigue crack growth**.
   * *Option B:* **Closed-die forging (Abaqus/Explicit)** of a gear blank or stepped shaft (forging tonnage, die fill, plastic strain, flash).
   * *Option C:* **CNC turning / gear-hobbing chip formation (Abaqus/Explicit)** with Johnson-Cook plasticity & damage (cutting forces & surface residual stress).
   * *Option D:* **Quenching or Welding thermal-mechanical residual stress (Abaqus/Standard)** on a gear tooth or welded housing seam.
2. **Manufacturing Process Plans (`manufacturing/`):** Complete shop-floor routing sheets (machines, fixtures, tooling, heat treatment, inspection) for the **Input Pinion Shaft** and **Housing**.
3. **Cast vs. Welded Housing DFMA & Break-Even Analysis (`Python` + `SolidWorks`):** Compare mass, stiffness (Stage 6), machining time, pattern/tooling amortization, and compute the exact **break-even batch volume** between $25$ and $500\text{ units/year}$.
4. **Design FMEA (`manufacturing/DFMEA.md`):** Full failure-mode risk table with RPN scores and verified design mitigations.
5. **Final Portfolio Package:** Publication-grade **Design Dossier PDF**, polished **GitHub README**, **6-slide LinkedIn carousel**, and quantified **Resume & JobVision** entries.

### C. Final Self-Verification Gate
* Can you defend every specification, standard, material, tolerance, mesh choice, and manufacturing cost decision in a 30-minute technical interview?

---

## Resources & References

### 1. Local Library in `resources/` (Already Available)
| Book | Edition / Author | Primary Stages |
| :--- | :--- | :---: |
| *Shigley’s Mechanical Engineering Design* | 11th Ed. (2020) — Budynas & Nisbett | Stages 0–6 (Ch. 1–20 + App. A) |
| *Engineering Materials 1: An Introduction to Properties, Applications and Design* | 3rd Ed. — Ashby & Jones | Stages 0, 2, 4–5, 7 |
| *Machine Elements Standards and Design Tables Handbook* | Valinezhad | Stages 0–3, 5 (DIN/ISO tables) |

### 2. Additional Reference Textbooks (For Later Stages)
* **Numerical Methods:** *Numerical Methods for Engineers* — Chapra & Canale (Stage 2)
* **Heat Transfer & Thermo:** *Fundamentals of Heat and Mass Transfer* — Incropera & DeWitt; *Thermodynamics* — Çengel & Boles (Stage 4)
* **Vibrations, Control & Measurements:** *Mechanical Vibrations* — S.S. Rao (Stage 4); *Modern Control Engineering* — Ogata; *Mechanical Measurements* — Figliola & Beasley (Stage 5)
* **FEM & CFD:** *A First Course in the Finite Element Method* — Logan; *An Introduction to CFD* — Versteeg & Malalasekera (Stage 6)
* **Manufacturing, Plasticity, Fracture & Economy:** *Manufacturing Engineering and Technology* — Kalpakjian; *Mechanical Metallurgy* — Dieter; *Fracture Mechanics* — Anderson; *Engineering Economy* — Blank & Tarquin (Stage 7)

### 3. Standards, Catalogs & Official Software Documentation
* **Standards:** ANSI/AGMA 2001-D04, ISO 6336, ISO 54, ISO 1328, ISO 281, DIN 6885, DIN 471/472, ASME Y14.5-2018 / ISO 1101, ISO 286, ISO 1302, ISO 898-1, VDI 2230, AWS D1.1 / ISO 2553, ISO/TR 14179, ISO 3448, ISO 20816-3
* **Catalogs & 3D Parts:** [SKF](https://www.skf.com/), [Schaeffler/FAG Medias](https://medias.schaeffler.com/), [TraceParts](https://www.traceparts.com/), [McMaster-Carr](https://www.mcmaster.com/), [MISUMI](https://us.misumi-ec.com/)
* **Software Hubs:** [MySolidWorks](https://my.solidworks.com/), [NumPy](https://numpy.org/doc/) / [SciPy](https://docs.scipy.org/doc/scipy/) / [Matplotlib](https://matplotlib.org/stable/), [MathWorks Academy](https://matlabacademy.mathworks.com/), [CoolProp](http://www.coolprop.org/), [F-Chart EES](https://fchartsoftware.com/ees/), [Ansys Innovation Courses](https://innovationspace.ansys.com/courses/), SIMULIA Abaqus Documentation
