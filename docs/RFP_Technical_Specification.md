# Request for Proposal (RFP) & Engineering Technical Specification
## Document ID: `RFP-HRG-15-2026-R0`

| Field | Details |
| :--- | :--- |
| **Issuing Organization** | Heavy Machinery & Bulk Handling Engineering Division *(Employer / Client)* |
| **Project Title** | Two-Stage Industrial Helical Speed Reducer & Integrated Drive Skid (`HRG-15`) |
| **Application** | Inclined Bulk-Material Belt Conveyor Drive (Mineral / Aggregate Handling) |
| **Assigned Design Engineer** | Sina Sharifi |
| **Issue Date** | 2026-12-24 |
| **Revision** | `Rev 0` (Baseline Specification — Released for Engineering) |

---

## 1. Executive Summary & Scope of Work

The Engineering Division requires the complete mechanical design, multiphysics verification, and manufacturing engineering package for a **two-stage parallel-shaft helical speed reducer** mounted on an integrated structural drive skid. The unit will couple a standard 4-pole industrial AC induction motor to the head-pulley drive shaft of an inclined bulk-material belt conveyor.

You are responsible for **all engineering decisions**—including material selection, gear geometry, shaft sizing, bearing and seal selection, housing architecture (cast vs. welded trade-off), thermal management, bolted/welded joint design, auxiliary safety components, 3D CAD with GD&T, FEA/CFD verification, nonlinear manufacturing simulation, DFMEA, and production costing—strictly meeting the requirements below.

---

## 2. Functional & Performance Requirements

| Parameter | Requirement | Notes / Constraints |
| :--- | :--- | :--- |
| **Rated Input Power ($P_{\text{nom}}$)** | $15.0\text{ kW}$ | Continuous nominal motor rating (IEC 160L frame class) |
| **Input Shaft Speed ($n_{\text{in}}$)** | $1450\text{ rpm}$ | Standard 4-pole, 50 Hz AC induction motor |
| **Target Nominal Ratio ($i_{\text{total}}$)** | $14.0 \pm 3\%$ | Acceptable range: $13.58 \le i_{\text{total}} \le 14.42$ |
| **Direction of Rotation** | Bidirectional capability; primary forward drive | Must prevent reverse rollback under full belt load during power loss |
| **Minimum Overall Mechanical Efficiency** | $\ge 94\%$ | At rated speed and steady-state operating temperature |
| **Target Operating Life ($L_{10h}$)** | $\ge 20{,}000\text{ hours}$ | Continuous 24/7 industrial operation ($\approx 2.3\text{ years}$ nonstop) |
| **Minimum System Reliability** | $\ge 99\%$ ($R \ge 0.99$) | Applies to gears, shafts (fatigue), and rolling bearings |

---

## 3. Load Spectrum & Duty Cycle

The conveyor experiences fluctuating bulk-material feed rates and occasional startup jams. All fatigue, bearing-life, and static-strength calculations must satisfy **both** the cumulative duty spectrum and peak overload conditions:

| Operating Regime | Load Fraction (% of $P_{\text{nom}}$) | Time Share (%) | Shock / Service Characteristic |
| :--- | :---: | :---: | :--- |
| **Light Load (Partial Belt)** | $75\%$ ($11.25\text{ kW}$) | $25\%$ | Uniform |
| **Nominal Continuous Duty** | $100\%$ ($15.0\text{ kW}$) | $60\%$ | Moderate shock |
| **Heavy Surge Load** | $125\%$ ($18.75\text{ kW}$) | $15\%$ | Moderate shock |
| **Peak Startup / Jam Overload** | $200\%$ ($2.0 \times T_{\text{nom}}$) | Rare transient ($\le 500$ cycles) | Must NOT yield any shaft, key, bolt, weld, or gear tooth |

* **Reverse Rollback Torque:** In the event of sudden motor power loss on the inclined conveyor, an external static reverse torque of $1.15 \times T_{\text{out,nom}}$ acts on the output shaft. The drive assembly must incorporate a **mechanical backstop or fail-safe holding brake** to arrest and hold this load safely.

---

## 4. Environmental, Thermal & Lubrication Constraints

| Parameter | Requirement |
| :--- | :--- |
| **Installation Environment** | Semi-sheltered outdoor industrial plant (dusty, non-corrosive atmosphere) |
| **Ambient Temperature Range** | $-10\,^\circ\text{C}$ (cold startup) to $+45\,^\circ\text{C}$ (peak summer continuous) |
| **Ambient Air Velocity** | Natural convection baseline ($v_{\text{air}} \approx 0.5\text{ m/s}$); forced fan or external cooler permitted *only* if passive finned housing exceeds oil limit |
| **Maximum Steady-State Oil Sump Temperature** | $\le 85\,^\circ\text{C}$ at $T_{\text{amb}} = 45\,^\circ\text{C}$ and $100\%$ continuous load |
| **Lubrication Method** | Splash lubrication (oil bath); must prove oil reaches upper gear mesh & bearings |
| **Sealing & Ingress Protection** | Zero oil leakage at split-line and shaft exits; dust-excluded radial lip seals; pressure-relief breather valve (cracking pressure $0.05\text{--}0.15\text{ bar}$) |

---

## 5. Mechanical, Structural & Dynamic Constraints

* **Configuration:** Horizontal, parallel-shaft, 2-stage helical speed reducer with a **horizontally split housing** (upper cover removable for inspection and maintenance without disturbing base mounting bolts).
* **Envelope & Mass Targets:**
  * Maximum gearbox housing footprint (excluding motor & skid): $\le 650\text{ mm (L)} \times 450\text{ mm (W)} \times 500\text{ mm (H)}$
  * Target dry gearbox mass (excluding motor & skid): $\le 180\text{ kg}$ (lighter is preferred if stiffness and cost targets are met)
* **Minimum Safety Factors:**
  * Gear tooth bending ($S_F$) $\ge 1.50$ | Gear tooth pitting ($S_H$) $\ge 1.25$ (per AGMA 2001 / ISO 6336)
  * Shaft fatigue safety factor ($n_f$) $\ge 1.80$ | Peak static yield safety factor ($n_y$) $\ge 1.50$
  * Bolted joints: Zero joint separation under $200\%$ peak overload; bolt fatigue safety factor $\ge 1.50$
  * Welded joints (skid & welded housing variant): Static safety factor $\ge 2.00$ under peak overload
* **Stiffness & Alignment Limits:**
  * Shaft slope at rolling bearings and gear meshes must remain strictly within bearing manufacturer and AGMA alignment limits under nominal load.
  * Bearing-bore relative deflection in the housing under nominal load must not degrade gear tooth contact distribution beyond allowable AGMA $K_m$ assumptions.
* **Vibration & Acoustics:**
  * Torsional natural frequencies and shaft critical speeds must have $\ge 20\%$ separation margin from all operating shaft speeds ($1\times, 2\times$) and both gear-mesh frequencies ($f_{m1}, f_{m2}$).
  * Vibration severity must comply with **ISO 20816-3** (Zone A/B — unrestricted long-term operation).
* **Drive Skid & Auxiliary Interfaces:**
  * Motor and gearbox shall be mounted on a **welded structural steel base skid** isolated from the foundation via **helical anti-vibration spring mounts**.
  * Input shaft connects to the motor via a **flexible coupling**; output shaft terminates in a keyed cylindrical shaft end ready for the conveyor head-pulley coupling.

---

## 6. Manufacturing, Maintainability & Production Volume Requirements

* **Maintenance Features:** Must include an inspection cover on the upper housing, oil-level sight glass, magnetic drain plug at the lowest sump point, oil-fill/breather port, lifting lugs/eyebolts rated for $2\times$ total dry mass, and **two hardened locating dowel pins** on the split flange for repeatable reassembly alignment.
* **Production Volume Scenario (For DFMA & Costing):**
  * **Pilot Batch:** $25\text{ units/year}$
  * **Scaled Production Target:** Up to $500\text{ units/year}$
  * *Engineering Requirement:* Evaluate both a **sand-cast grey iron housing** and a **welded steel-plate housing**, and report the exact **break-even batch volume** and manufacturing routing sheets for key components.

---

## 7. Mandatory Standards & Codes

All designs, calculations, and drawings must comply with:
* **Gears:** ANSI/AGMA 2001-D04 or ISO 6336; ISO 54 (modules); ISO 1328 (gear accuracy)
* **Bearings:** ISO 281 (life rating); standard SKF / FAG catalog components
* **Shaft Hardware:** DIN 6885 (parallel keys); DIN 471/472 (retaining rings)
* **Tolerancing & Drawings:** ASME Y14.5-2018 or ISO 1101 (GD&T); ISO 286 (limits & fits); ISO 1302 (surface finish)
* **Fasteners & Welds:** ISO 898-1 & VDI 2230 (bolts); AWS D1.1 / ISO 2553 (welds)
* **Thermal, Lubrication & Vibration:** ISO/TR 14179; ISO 3448 (ISO VG oils); ISO 20816-3

---

## 8. Required Engineering Deliverables (Contract Milestones)

To close out this RFP, you must deliver the complete package tracked in [docs/MASTER_PLAN.md](MASTER_PLAN.md):
1. **Material Selection & Sizing Package** (Ashby screening, AGMA gear rating, shaft fatigue/deflection, Monte Carlo reliability, bearing/key/bolt/weld/spring/brake calculations).
2. **CAD & Manufacturing Drawing Package** (Full parametric SolidWorks assembly, zero-interference report, indented BOM with Make-vs-Buy, 2D GD&T shop drawings with ISO fits, and axial tolerance stack-up).
3. **Thermal, Lubrication, Vibration & Control Package** (EES/CoolProp thermal rating, MATLAB Campbell diagram, Simulink drive control & chipped-tooth fault detection).
4. **3D Multiphysics Verification Package** (Ansys Mechanical structural/modal/thermal-structural FEA with mesh convergence, Ansys Fluent VOF oil-splash & CHT, and Analytical-vs-FEA V&V table).
5. **Nonlinear Solid Mechanics & Production Package** (Two nonlinear Abaqus studies, manufacturing routing sheets, Cast-vs-Welded break-even cost model, DFMEA, and Engineering Revision Log).

---

*End of Request for Proposal (`RFP-HRG-15-2026-R0`). Proceed to Stage 0 deliverables.*
