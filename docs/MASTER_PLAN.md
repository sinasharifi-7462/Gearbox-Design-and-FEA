# Multi-Stage Self-Directed Master Plan
## Project: Two-Stage Industrial Helical Gearbox & Drive Skid System

> **Philosophy of This Plan:** You will not be handed formulas, step-by-step answers, or design choices. Each stage begins with an explicit **Learning Syllabus**—assuming you start from zero on that stage's topics—telling you *exact* textbook chapters, standards, material properties, and software modules to master first. Only after studying do you execute the **Independent Deliverables** and pass the **Self-Verification Gate**.

---

## Master Roadmap Overview

```mermaid
flowchart LR
    S0["Stage 0\nCharter & Materials"] --> S1["Stage 1\nGears & Kinematics"]
    S1 --> S2["Stage 2\nShafts, Fatigue & Bearings"]
    S2 --> S3["Stage 3\n3D CAD, GD&T & Fits"]
    S3 --> S4["Stage 4\nThermal, Fluids & Vibrations"]
    S4 --> S5["Stage 5\nBolts, Welds, Springs & Control"]
    S5 --> S6["Stage 6\nAnsys FEA & CFD"]
    S6 --> S7["Stage 7\nAbaqus, Production & Economics"]
```

| Stage | Core Focus | Primary Tools | UT Course Alignment |
| :---: | :--- | :--- | :--- |
| **0** | Project Charter, Standards & Material Selection | Git, Markdown, LaTeX/Word | Intro to ME, Materials Science |
| **1** | Gear-Train Kinematics, 3D Forces & Gear Rating | Python | Statics, Dynamics, Machine Design 1 |
| **2** | Shafts, Deflection, Fatigue, Keys & Bearings | Python, MATLAB | Mech. of Materials 1–2, Num. Methods, Stats, Machine Design 1–2 |
| **3** | Parametric 3D CAD, GD&T, ISO Fits & Stack-Up | SolidWorks, Python | Eng. Drawing, Machine Tools Workshop, Metrology |
| **4** | Thermal Balance, Lubrication & Torsional Vibrations | EES, CoolProp, MATLAB | Thermo 1–2, Fluids 1–2, Heat Transfer 1, Vibrations |
| **5** | Bolts, Welds, Springs, Brakes/Couplings & Control | SolidWorks, Python, MATLAB | Machine Design 2, Welding, Control, Measurement |
| **6** | 3D Structural/Modal FEA & Oil-Splash / CHT CFD | Ansys Mechanical & Fluent | Applied FEM, CFD, Heat Transfer 2 |
| **7** | Nonlinear Forming/Contact/Fracture, DFMA & Costing | Abaqus, SolidWorks, Python | Manufacturing Processes, Plasticity, Fatigue, DFMA, Economy |

---

## Stage 0 — Project Charter, Standards Architecture & Material Selection
**Goal:** Establish your industrial design specification, repository structure, and formal material selection framework before writing a single equation.

### A. What You Must Learn First
* **Books & Chapters:**
  * *Shigley’s Mechanical Engineering Design* (Budynas & Nisbett): **Ch. 1** (Design process, safety factors, standards, codes) & **Ch. 2** (Materials: stress-strain, strength vs. hardness, toughness, hardenability, heat treatments, statistical material properties).
  * *Materials Selection in Mechanical Design* (Michael Ashby): **Ch. 4–6** (Material property charts, Ashby performance indices, screening & ranking).
  * *Materials Science and Engineering* (Callister): **Ch. 10–11** (TTT/CCT diagrams, carburizing, nitriding, induction hardening, grey cast iron vs. ductile iron vs. structural steels).
* **Material Classes & Properties to Research:**
  * *Case-hardening alloy steels* (e.g., AISI 8620, 20MnCr5, 18CrNiMo7-6): core yield/UTS, surface HRC after carburizing, effective case depth, fracture toughness.
  * *Through-hardening shaft steels* (e.g., AISI 4140, 4340, 1045): fatigue endurance limit, notch sensitivity, machinability.
  * *Housing materials*: Grey Cast Iron (EN-GJL-250 / ASTM Class 35) vs. Ductile Iron vs. Structural Steel (S235JR / ASTM A36) — compare elastic modulus, tensile vs. compressive strength, **vibration damping capacity**, weldability, and castability.
* **Software & Workflow Skills to Master:**
  * **Git & GitHub:** Repository creation, branching, `.gitignore`, clean `README.md` formatting, commit conventions.
  * **Documentation:** Choose either **LaTeX** (IEEE/engineering report template) or structured Markdown-to-PDF for your living *Design Dossier*.

### B. Independent Deliverables
1. **Design Requirements Document (DRD):** Define your target application (e.g., industrial conveyor/mixer), input power, input speed, target reduction ratio, duty cycle (hours/day, shock-load class), target life ($L_{10h}$), reliability target, ambient temperature range, and max weight/envelope constraints.
2. **Ashby Material Selection Report:** Screen and rank candidate materials for (a) gears, (b) shafts, and (c) housing (both cast and welded options) with justified trade-offs.
3. **Engineering Portfolio Repo:** Initialize your GitHub repository with folders `/docs`, `/calculations`, `/cad`, `/fea_cfd`, `/manufacturing`, and a **Revision Log** (`Rev 0.0`).

### C. Self-Verification Gate
* Can you justify every selected material using quantitative mechanical properties (not "because steel is strong")?
* Are all operating boundary conditions (torque, speed, ambient temp, shock factor, target life) unambiguously fixed?

---

## Stage 1 — Gear-Train Kinematics, 3D Forces & AGMA/ISO Gear Rating
**Goal:** Size both gear stages from scratch and prove they will survive both **tooth-root bending** and **surface pitting** for your target life.

### A. What You Must Learn First
* **Books & Chapters:**
  * *Shigley*: **Ch. 13** (Gears — General: involute geometry, contact ratio, interference & undercutting, spur & helical geometry, gear trains, force analysis), **Ch. 14** (Spur & Helical Gears: Lewis bending, AGMA bending & pitting equations, all modification factors $K_o, K_v, K_s, K_m, K_B, J, I, Z_N, Y_N, C_p$).
  * *Machine Design: An Integrated Approach* (Norton): Gear design chapter (cross-reference for helical geometry & hunting-tooth practice).
* **Standards to Study:**
  * **ANSI/AGMA 2001-D04** (or **ISO 6336-1/2/3**): Fundamental rating factors for involute spur and helical gear teeth, ISO/AGMA quality numbers ($Q_v$ / ISO 1328).
  * **ISO 54 / DIN 780:** Standard metric gear modules (preferred series).
* **Material Properties to Research:**
  * AGMA allowable bending stress ($S_t$) and allowable contact stress ($S_c$) for Grade 1 vs. Grade 2 carburized/case-hardened gears; Poisson’s ratio and elastic modulus for elastic coefficient ($C_p$).
* **Software Modules to Master:**
  * **Python:** `numpy`, `scipy`, `matplotlib`, structured functions/classes (OOP or modular scripts), reading/writing CSV/JSON design tables, and clean engineering plotting.

### B. Independent Deliverables
1. **Gear-Train Ratio & Geometry Optimizer (`Python`):** Script that splits $i_{\text{total}}$ into $i_1$ and $i_2$, enforces standard metric modules, prevents undercutting, enforces hunting-tooth ratios, selects helix angle & face width, and checks center-distance compatibility.
2. **Full AGMA Rating Solver (`Python`):** Computes 3D mesh forces ($F_t, F_r, F_a$), bending safety factor ($S_F$), and pitting safety factor ($S_H$) for all 4 gears across your target life.
3. **Hand-Calculation Verification Sheet:** One complete manual calculation of Stage 1 pinion to verify your Python code has zero bugs.

### C. Self-Verification Gate
* Do both stages have balanced safety factors (neither wildly over-designed nor below AGMA minimums)?
* Did you check whether helix hand directions (LH vs. RH) on the intermediate shaft **cancel** rather than **add** axial thrust forces?

### D. Employer / LinkedIn Milestone
* *Post #1:* Share your Python AGMA sizing tool + a clean plot showing how safety factor and gearbox center distance trade off against module and helix angle.

---

## Stage 2 — Shafts, 3D Deflection, Fatigue, Keys & Rolling Bearings
**Goal:** Design all three stepped shafts, their torque-transferring elements, and their rolling-element bearings for both static peak load and infinite/finite fatigue life.

### A. What You Must Learn First
* **Books & Chapters:**
  * *Shigley*: **Ch. 3** (3D load & stress analysis, combined stresses, shrink-fit pressures), **Ch. 4** (Beam deflection, singularity functions, Castigliano’s theorem), **Ch. 5** (Static failure: von Mises / Distortion Energy), **Ch. 6** (Fatigue: S–N curves, Marin factors $k_a\dots k_e$, notch sensitivity $q$, $K_f$, Goodman/ASME-Elliptic, **Miner’s cumulative damage rule**), **Ch. 7** (Shafts, shoulders, stress concentrations, keys, splines, retaining rings, critical speeds via Rayleigh & Dunkerley), **Ch. 11** (Rolling-contact bearings: radial + axial equivalent load $P$, $X/Y$ factors, $L_{10}$ and reliability-adjusted $L_{10a}$, tapered-roller bearing thrust induction).
  * *Numerical Methods for Engineers* (Chapra & Canale): Numerical integration (trapezoidal/Simpson) and finite-difference beam deflection for variable-cross-section stepped shafts.
* **Standards & Catalogs to Study:**
  * **ISO 281:** Dynamic load ratings and rating life of rolling bearings.
  * **SKF or FAG Rolling Bearings General Catalog:** Real bearing designations, dimensions ($d, D, B$), dynamic/static ratings ($C, C_0$), limiting speeds, and minimum shoulder heights.
  * **DIN 6885:** Parallel keys and keyways.
  * **DIN 471 / DIN 472:** External and internal retaining rings (circlips).
* **Software Modules to Master:**
  * **Python:** `scipy.integrate`, `scipy.stats` (Monte Carlo simulation for probabilistic fatigue safety factor using scatter in load and endurance limit).
  * **MATLAB (Optional/Cross-check):** Matrix stiffness / beam-element formulation for stepped-shaft deflection & Rayleigh critical speed.

### B. Independent Deliverables
1. **3D Shaft Mechanics & Deflection Solver (`Python`/`MATLAB`):** For all 3 shafts, generate shear, bending (XY & XZ planes), torque, axial force, slope, and deflection plots—accounting for actual stepped diameters.
2. **Fatigue & Static Safety Report:** Evaluate every critical shoulder, keyway, and retaining-ring groove using Shigley Ch. 5–7, plus a **Monte Carlo reliability check** (`Python`).
3. **Bearing & Shaft-Component Selection Sheet:** Real SKF/FAG part numbers, $L_{10a}$ life calculations (including induced axial thrust if using tapered rollers in X or O arrangement), DIN 6885 key shear/crushing checks, and critical speed margin check.

### C. Self-Verification Gate
* Are shaft slopes at all bearing seats and gear meshes strictly within catalog/AGMA misalignment limits?
* Do all bearing shoulders clear the bearing chamfer radius without interfering with the outer/inner race?

### D. Employer / LinkedIn Milestone
* *Post #2:* Publish your 3D stepped-shaft bending/deflection plots and Monte Carlo fatigue-reliability histogram.

---

## Stage 3 — Parametric 3D CAD, GD&T, ISO Fits & Tolerance Stack-Up
**Goal:** Turn your analytical dimensions into a fully constrained, manufacturable 3D SolidWorks assembly and professional 2D shop drawings.

### A. What You Must Learn First
* **Books & References:**
  * *Machinery’s Handbook* (Oberg et al.): Limits & Fits, Threads, Keys, Surface Roughness ($R_a$).
  * *Geometric Dimensioning and Tolerancing* (Cogorno or Krulikowski): Feature Control Frames, Datum Reference Frames (A–B–C), Material Condition Modifiers (MMC/LMC), Runout vs. Concentricity, True Position, Flatness, Perpendicularity.
* **Standards to Study:**
  * **ASME Y14.5-2018** (or **ISO 1101**): GD&T symbols and rules.
  * **ISO 286-1/2:** Limits and fits (hole-basis system: `H7/k6`, `H7/m6`, `H7/g6`, `H7/p6`—learn *which* fit goes on rotating-load bearing rings, sliding covers, press-fit gears, and locating dowel pins).
  * **ISO 1302:** Surface texture ($R_a$) symbols for bearing journals, oil-seal surfaces, gear flanks, and split-line mating faces.
* **Software Modules to Master:**
  * **SolidWorks:**
    * *Part Modeling:* Equations & global variables, Design Tables (configurations), Hole Wizard, Gear modeling (true involute profiles or Toolbox customization), Ribs/Drafts/Fillets for cast housings.
    * *Assemblies:* Top-down assembly modeling, subassemblies, **Interference Detection**, **Clearance Verification**, Exploded Views, Section Views, **Bill of Materials (BOM)** with custom properties (Part No., Material, Mass, Make/Buy).
    * *Drawings:* Multi-sheet drawings, section/detail views, Hole Callouts, **Geometric Tolerance (GD&T)** symbols, Datum Features, Surface Finish symbols, ISO Fit tolerances.
  * **Python:** 1D Worst-Case, Root-Sum-Square (RSS), and Monte Carlo axial tolerance stack-up script.

### B. Independent Deliverables
1. **Complete Parametric SolidWorks Assembly:** 3 shafts, 4 helical gears, bearings (downloaded STEP models from SKF/TraceParts), DIN keys, circlips, Viton radial oil lip seals, end caps, gaskets/shims, split ribbed housing (upper + lower halves), locating dowel pins, inspection cover, oil level sight glass, magnetic drain plug, and breather.
2. **Zero-Interference & Mass-Property Check:** Verified assembly report + complete indented **BOM** (Make vs. Buy).
3. **Production-Grade 2D Drawings (PDF):** Full GD&T + ISO fits + $R_a$ drawings for (a) Intermediate Shaft, (b) Stage 2 Gear, and (c) Lower Housing.
4. **Axial Tolerance Stack-Up Study (`Python`):** Prove that bearing endplay/preload remains within SKF limits under manufacturing tolerances.

### C. Self-Verification Gate
* Can a machinist fabricate the shaft and housing *solely* from your 2D drawings without calling you to ask a single question?
* Can the gearbox actually be **assembled and disassembled** physically (assembly sequence check)?

### D. Employer / LinkedIn Milestone
* *Post #3:* High-resolution SolidWorks cutaway + exploded render alongside one crisp 2D GD&T shop drawing.

---

## Stage 4 — Thermal Management, Lubrication & Torsional Vibrations
**Goal:** Prove the gearbox won't overheat its oil and won't hit a destructive torsional or mesh-frequency resonance.

### A. What You Must Learn First
* **Books & Chapters:**
  * *Fundamentals of Heat and Mass Transfer* (Incropera & DeWitt): **Ch. 3** (1D conduction, thermal resistance networks, **extended surfaces/fins**), **Ch. 7 & 9** (External forced & free convection over vertical/horizontal surfaces & fin arrays), **Ch. 12–13** (Surface radiation).
  * *Thermodynamics: An Engineering Approach* (Çengel): Energy balance for steady-state & transient lumped thermal systems.
  * *Mechanical Vibrations* (S.S. Rao): **Ch. 4–6** (Multi-DOF free & forced vibration, eigenvalue problems, modal coordinates, torsional systems, geared rotor inertia reflection, Campbell diagrams).
  * *Shigley*: **Ch. 12** (Lubrication regimes, viscosity vs. temperature, Petroff’s equation, Raimondi–Boyd charts).
* **Standards to Study:**
  * **ISO/TR 14179-1/2:** Gearboxes — Thermal capacity calculation (mesh, bearing, seal, and churning power losses).
  * **ISO 3448:** Industrial liquid lubricants — ISO Viscosity Grades (e.g., ISO VG 150, 220, 320).
  * **ISO 20816-1/3:** Mechanical vibration — Evaluation of machine vibration severity.
* **Software Modules to Master:**
  * **EES (Engineering Equation Solver):** Writing implicit nonlinear equation sets, unit consistency checking, **Parametric Tables**, **Plot Windows**, and **Uncertainty Propagation**.
  * **CoolProp:** Calling `PropsSI` in **Python** (and/or EES/MATLAB wrapper) for air, water/glycol, and thermal fluids; implementing ASTM D341 (Walther) viscosity–temperature models for gear oils alongside CoolProp air/coolant properties.
  * **MATLAB:** `eig()` for natural frequencies & mode shapes, `ode45()` for transient torsional response with time-varying gear-mesh stiffness, `fft()` for frequency-domain spectrum plotting.

### B. Independent Deliverables
1. **Gearbox Power-Loss & Thermal Rating Model (`EES` + `CoolProp`):** Compute mesh, bearing, seal, and churning losses; solve steady-state oil sump temperature with and without housing cooling fins; determine whether natural convection is enough or if a fan/oil-cooler is needed.
2. **Lubricant Selection & Film Check (`Python` + `CoolProp`):** Select ISO VG oil grade, plot viscosity vs. temperature, and compute operating lubrication regime.
3. **Multi-DOF Torsional & Gear-Mesh Vibration Model (`MATLAB`):** Reflect inertias & stiffnesses, solve eigenvalues/mode shapes, generate a **Campbell Diagram** (checking 1×, 2× shaft speeds and both gear-mesh frequencies $f_{m1}, f_{m2}$ against natural frequencies), and simulate transient startup torque.

### C. Self-Verification Gate
* Does steady-state oil sump temperature stay safely below $85\text{--}90\,^\circ\text{C}$ at max ambient temperature?
* Is there at least a $15\text{--}20\%$ separation margin between operating shaft/mesh frequencies and every torsional natural frequency?

### D. Employer / LinkedIn Milestone
* *Post #4:* EES thermal-balance parametric plot (oil temp vs. fin geometry/ambient temp) + MATLAB Campbell diagram.

---

## Stage 5 — Bolts, Welds, Springs, Brakes/Couplings & System Control
**Goal:** Complete the remaining chapters of **Shigley (Part Design 2)** by engineering every joint, auxiliary element, drive skid, and control/monitoring loop.

### A. What You Must Learn First
* **Books & Chapters:**
  * *Shigley*: **Ch. 8** (Bolts, thread standards, stiffness $k_b$ and $k_m$, preload $F_i$, joint separation, fatigue, eccentric shear), **Ch. 9** (Welding: fillet & butt welds, throat stress, bending/torsion of weld groups, fatigue of welds, adhesives), **Ch. 10** (Helical compression springs: Wahl factor, buckling, surge frequency, fatigue), **Ch. 16** (Flexible couplings, friction clutches/brakes, energy dissipation), **Ch. 17** (Optional V-belt / roller-chain input drive).
  * *Modern Control Engineering* (Ogata) or *Control Systems Engineering* (Nise): Transfer functions, DC/AC motor-load modeling, PID tuning, Bode/root-locus stability.
  * *Theory and Design for Mechanical Measurements* (Figliola & Beasley): Accelerometers, strain gauges, thermocouples, sampling rate (Nyquist), aliasing, signal filtering.
* **Standards to Study:**
  * **ISO 898-1:** Mechanical properties of metric steel bolts (Property Classes 8.8, 10.9, 12.9).
  * **VDI 2230:** Systematic calculation of high-duty bolted joints (overview of preload & embedding loss).
  * **AWS D1.1** or **ISO 2553:** Structural welding symbols and allowable weld stresses.
* **Software Modules to Master:**
  * **SolidWorks Weldments:** Structural members, trim/extend, gussets, end caps, **Weld Beads**, Cut Lists.
  * **MATLAB & Simulink:** Modeling a motor–gearbox–load plant, PID speed/torque controller, and **Signal Processing Toolbox** (FFT & envelope analysis for bearing/gear fault detection).
  * **Python:** Modular calculators for Shigley Ch. 8, 9, 10, 16.

### B. Independent Deliverables
1. **Bolted Joint Design (`Python`):** Split-housing flange bolts (with gasket stiffness), bearing end-cap bolts (resisting axial helical thrust), and base anchor bolts (eccentric shear + overturning).
2. **Welded Steel Housing & Drive Skid (`SolidWorks Weldments` + `Python`):** Design a welded steel mounting skid + welded housing variant with full weld-group stress checks and AWS/ISO weld callouts on 2D drawings.
3. **Springs, Coupling & Backstop Brake (`Python` + `SolidWorks`):** Size (a) the breather pressure-relief valve spring + anti-vibration skid springs, (b) the motor-to-gearbox flexible coupling, and (c) an output holding brake / backstop to prevent conveyor rollback.
4. **Drive Control & Fault-Diagnosis Simulator (`MATLAB/Simulink`):** Closed-loop motor-gearbox speed controller + synthetic accelerometer fault-detection script that identifies a chipped gear tooth from noisy vibration data.

### C. Self-Verification Gate
* Do all bolted joints maintain positive clamping force (no joint separation / oil leak) under peak shock torque?
* Does your Simulink controller handle a sudden 50% load step without excessive torque overshoot on the gear teeth?

### D. Employer / LinkedIn Milestone
* *Post #5:* Welded drive-skid CAD + Simulink step-response & FFT chipped-tooth fault detection plot.

---

## Stage 6 — 3D Multiphysics Verification (Ansys Mechanical & Fluent)
**Goal:** Validate your analytical hand/Python/EES/MATLAB models using 3D Finite Element Analysis (FEA) and Computational Fluid Dynamics (CFD).

### A. What You Must Learn First
* **Books & Theory:**
  * *A First Course in the Finite Element Method* (Logan) or *Finite Element Procedures* (Bathe): Element types (tet vs. hex, linear vs. quadratic), shape functions, stiffness matrix, stress singularities, **mesh convergence**, boundary conditions, contact algorithms (Bonded, No-Separation, Frictional, Augmented Lagrange).
  * *An Introduction to Computational Fluid Dynamics* (Versteeg & Malalasekera): Finite volume method, turbulence models ($k\text{-}\omega$ SST), wall $y^+$, **Volume of Fluid (VOF)** multiphase flow, **Conjugate Heat Transfer (CHT)**, Moving Reference Frame (MRF) / Sliding Mesh.
* **Software Modules to Master:**
  * **Ansys SpaceClaim / DesignModeler:** Geometry defeaturing (removing tiny fillets/threads/logos that ruin meshes), fluid-volume extraction.
  * **Ansys Mechanical:** Structured/hex-dominant & inflation meshing, Remote Points & Bearing Loads, Bolt Pretension, Frictional Contact, **Static Structural**, **Modal Analysis**, **Steady-State Thermal**, and **Thermal-Structural Coupling**.
  * **Ansys Fluent:** Multiphase **VOF** (air + gear oil), Sliding Mesh or MRF for rotating gears, CHT (solid housing + internal oil/air + external air convection), residual & monitor convergence.

### B. Independent Deliverables
1. **Mesh-Convergence Study:** Prove your shaft/housing peak stress and deflection change by $<2\%$ across at least 3 mesh refinements.
2. **Housing Stiffness & Shaft-Housing Structural FEA (`Ansys Mechanical`):** Apply bearing reactions + bolt preload; extract bearing-bore deflections and verify gear-mesh alignment; document **Rev A $\to$ Rev B** rib/wall improvements if deflections exceed limits.
3. **3D Coupled Modal & Thermal-Structural FEA (`Ansys Mechanical`):** Extract natural frequencies/mode shapes and thermal expansion distortion; compare directly against Stage 4 MATLAB & EES results.
4. **Oil-Splash Lubrication & Finned-Housing CHT (`Ansys Fluent`):** Verify oil reaches the upper gear mesh and bearings at operating speed, and validate housing surface temperatures against Stage 4 EES.

### C. Self-Verification Gate
* Build a **Verification & Validation (V&V) Table** comparing Stage 1–5 analytical values vs. Ansys results. Any discrepancy $>10\%$ must be physically explained (e.g., 3D geometry/stiffness effects) or traced to a modeling error and fixed.

### D. Employer / LinkedIn Milestone
* *Post #6:* Side-by-side **Analytical vs. Ansys Validation Table**, housing stress/deflection contour (Rev A vs. Rev B), and Fluent oil-splash animation/snapshot.

---

## Stage 7 — Nonlinear Solid Mechanics, Manufacturing Simulation, DFMA & Production Economics
**Goal:** Bring together your passion for **Solid Mechanics & Methods of Production** with nonlinear Abaqus simulations, real manufacturing planning, DFMEA, and production costing—then publish the final employer-ready dossier.

### A. What You Must Learn First
* **Books & Chapters:**
  * *Manufacturing Engineering and Technology* (Kalpakjian & Schmid): Bulk deformation (**closed-die forging**), sand casting & solidification defects, machining & gear manufacturing (**hobbing, shaping, grinding**), heat treatment & surface engineering, **DFMA**.
  * *Mechanical Metallurgy* (Dieter) or *Plasticity* (Hosford): Yield criteria (von Mises, Tresca), strain hardening (Hollomon, **Johnson-Cook** plasticity & damage), residual stresses.
  * *Fracture Mechanics* (Anderson): Linear Elastic Fracture Mechanics ($K_I, K_{Ic}$), **Paris Law** fatigue crack growth, XFEM basics.
  * *Engineering Economy* (Blank & Tarquin): Fixed vs. variable costs, tooling/pattern amortization, break-even analysis.
* **Software Modules to Master:**
  * **Abaqus/CAE (Standard & Explicit):**
    * *Nonlinear Contact & Plasticity:* Surface-to-surface finite-sliding contact, elasto-plastic material definitions, stabilization, mass scaling (Explicit), ALE adaptive meshing / element deletion.
    * *Choose at least TWO of the following Abaqus studies:*
      1. **3D Nonlinear Gear Tooth-Pair Contact & XFEM Root Crack Growth** (compare contact pressure vs. Stage 1 Hertzian/AGMA theory; simulate fatigue crack path).
      2. **Closed-Die Forging Simulation (Abaqus/Explicit)** of a gear blank or stepped shaft (predict forging tonnage, die fill, effective plastic strain, flash).
      3. **Metal Cutting / Turning Chip Formation (Abaqus/Explicit)** with Johnson-Cook plasticity & damage (predict cutting forces & residual stress on shaft surface).
      4. **Carburizing/Quenching or Welding Thermal-Mechanical Residual Stress (Abaqus/Standard)** on the gear tooth or welded housing seam.
  * **Python:** Parametric production cost model (material + machining time + heat treatment + tooling amortization + assembly) for break-even analysis.

### B. Independent Deliverables
1. **Two Nonlinear Abaqus Studies:** Complete with material-model justification, energy-balance checks (for Explicit: kinetic energy $\ll$ internal energy in quasi-static forming), and comparison against analytical theory.
2. **Manufacturing Process Plan (Routing Sheet):** Step-by-step shop-floor sequence (machines, fixtures, tooling, heat treatment, inspection) for the **Input Pinion Shaft** and **Housing**.
3. **Cast vs. Welded Housing DFMA & Break-Even Analysis (`Python` + `SolidWorks`):** Compare sand-cast GG25 vs. welded S235JR housing across mass, stiffness (from Stage 6), machining hours, pattern cost, and calculate the **exact break-even batch size**.
4. **Design FMEA (DFMEA):** Complete failure-mode table (pitting, spalling, shaft fatigue, seal leak, bolt loosening, resonance, overheating) with Severity/Occurrence/Detection (RPN) and verified mitigations.
5. **Final Employer-Ready Portfolio Package:**
   * Publication-grade **Design Dossier PDF** (with Executive Summary, V&V Matrix, DFMEA, Rev Log, and 2D GD&T drawings).
   * Polished **GitHub Repository** with clean README & visuals.
   * **6-Slide LinkedIn Carousel** + tailored **Resume & JobVision** project entries.

### C. Final Self-Verification Gate
* Could you sit in a 30-minute technical interview with a senior mechanical design engineer and defend *every* number, standard, material, tolerance, mesh choice, and manufacturing decision in your dossier?

---

## Suggested Tracking Habit (To Keep Momentum)
* **Log every "Rev A $\to$ Rev B" change** in a simple `CHANGELOG.md` inside your repo—mistakes you catch and fix are your strongest proof of real engineering thinking.
* **Never skip the hand-check** before running Python, EES, Ansys, or Abaqus.
* **Publish one short LinkedIn update per stage**—by Stage 7, you will have an 8-part public engineering portfolio ready for internships, JobVision, and BSc thesis proposals.

---

## Resources & References

### 1. Core Engineering Textbooks
| Domain | Book & Authors | Used In |
| :--- | :--- | :---: |
| **Machine Design** | *Shigley’s Mechanical Engineering Design* — Budynas & Nisbett | Stages 0–2, 4–5 |
| **Machine Design (Alt.)** | *Machine Design: An Integrated Approach* — Robert L. Norton | Stages 1–2, 5 |
| **Materials Selection** | *Materials Selection in Mechanical Design* — Michael F. Ashby | Stage 0 |
| **Materials Science** | *Materials Science and Engineering: An Introduction* — Callister & Rethwisch | Stages 0–1, 7 |
| **Machining & Shop Reference** | *Machinery’s Handbook* — Oberg et al. | Stages 2–3 |
| **GD&T** | *Geometric Dimensioning and Tolerancing* — Cogorno / Krulikowski | Stage 3 |
| **Numerical Methods** | *Numerical Methods for Engineers* — Chapra & Canale | Stage 2 |
| **Heat Transfer** | *Fundamentals of Heat and Mass Transfer* — Incropera & DeWitt | Stage 4 |
| **Thermodynamics** | *Thermodynamics: An Engineering Approach* — Çengel & Boles | Stage 4 |
| **Vibrations** | *Mechanical Vibrations* — Singiresu S. Rao | Stage 4 |
| **Control Systems** | *Modern Control Engineering* — Ogata (or *Control Systems Engineering* — Nise) | Stage 5 |
| **Measurements** | *Theory and Design for Mechanical Measurements* — Figliola & Beasley | Stage 5 |
| **FEM** | *A First Course in the Finite Element Method* — Daryl L. Logan | Stage 6–7 |
| **CFD** | *An Introduction to Computational Fluid Dynamics* — Versteeg & Malalasekera | Stage 6 |
| **Manufacturing** | *Manufacturing Engineering and Technology* — Kalpakjian & Schmid | Stage 7 |
| **Plasticity & Metallurgy** | *Mechanical Metallurgy* — George E. Dieter / *Plasticity* — William F. Hosford | Stage 7 |
| **Fracture Mechanics** | *Fracture Mechanics: Fundamentals and Applications* — T. L. Anderson | Stage 7 |
| **Engineering Economy** | *Engineering Economy* — Blank & Tarquin | Stage 7 |

### 2. Engineering Standards & Industrial Catalogs
* **Gears:** ANSI/AGMA 2001-D04, ISO 6336 (Parts 1–3), ISO 54 / DIN 780, ISO 1328
* **Bearings & Seals:** ISO 281, [SKF Rolling Bearings Catalog](https://www.skf.com/), [Schaeffler / FAG Medias](https://medias.schaeffler.com/), [SKF Radial Shaft Seals](https://www.skf.com/)
* **Shaft Hardware:** DIN 6885 (Keys), DIN 471 / DIN 472 (Retaining Rings)
* **GD&T, Fits & Surface Finish:** ASME Y14.5-2018 / ISO 1101, ISO 286-1/2 (Limits & Fits), ISO 1302
* **Bolts & Welds:** ISO 898-1, VDI 2230, AWS D1.1 / ISO 2553
* **Thermal, Oils & Vibrations:** ISO/TR 14179-1/2, ISO 3448 (ISO VG Oils), ISO 20816-1/3
* **3D Standard Part Libraries:** [TraceParts](https://www.traceparts.com/), [McMaster-Carr](https://www.mcmaster.com/), [MISUMI](https://us.misumi-ec.com/)

### 3. Software Documentation & Official Learning Hubs
* **SolidWorks:** [MySolidWorks](https://my.solidworks.com/) & Built-in SolidWorks Tutorials (Assemblies, Weldments, Drawings, GD&T)
* **Python Scientific Stack:** [NumPy Docs](https://numpy.org/doc/), [SciPy Docs](https://docs.scipy.org/doc/scipy/), [Matplotlib Docs](https://matplotlib.org/stable/)
* **MATLAB & Simulink:** [MathWorks Onramp Courses](https://matlabacademy.mathworks.com/) (MATLAB, Simulink, Control Design, Signal Processing)
* **CoolProp:** [CoolProp Official Documentation & Python/EES Wrappers](http://www.coolprop.org/)
* **EES:** [F-Chart Software EES Manual & Tutorials](https://fchartsoftware.com/ees/)
* **Ansys:** [Ansys Innovation Courses (Free)](https://innovationspace.ansys.com/courses/) — Mechanical, Meshing, Fluent CFD, Contact & Modal
* **Abaqus:** Dassault Systèmes SIMULIA Abaqus Documentation (Getting Started with Abaqus: Interactive Edition, Example Problems Guide, Benchmarks Guide)

