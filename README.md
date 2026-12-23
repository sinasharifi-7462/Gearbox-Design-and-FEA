# Gearbox Design and FEA — Two-Stage Industrial Helical Speed Reducer

> **End-to-end mechanical design, multiphysics simulation, and manufacturing engineering of a 2-stage industrial helical gearbox and drive skid system.**

[![Status](https://img.shields.io/badge/Status-Stage%200%20In%20Progress-blue)](#project-roadmap)
[![Standards](https://img.shields.io/badge/Standards-AGMA%202001%20%7C%20ISO%20281%20%7C%20ASME%20Y14.5-green)](#engineering-standards)

---

## Project Overview

This repository documents a self-directed, multi-stage mechanical engineering capstone project covering the full engineering lifecycle of a **two-stage industrial helical gearbox and drive skid**—from initial material selection and analytical sizing (following *Shigley’s Mechanical Engineering Design*) to parametric 3D CAD with GD&T, thermal-fluid and vibration modeling, 3D FEA/CFD verification, nonlinear manufacturing simulation, DFMA, and production costing.

**Project Specification (RFP):** See [docs/RFP_Technical_Specification.md](docs/RFP_Technical_Specification.md)  
**Full Learning & Execution Roadmap:** See [docs/MASTER_PLAN.md](docs/MASTER_PLAN.md)

---

## Engineering Software Stack

| Domain | Tools |
| :--- | :--- |
| **3D CAD, Assemblies, Weldments & 2D GD&T** | SolidWorks |
| **Analytical Solvers, Optimization, Reliability & Costing** | Python (`numpy`, `scipy`, `matplotlib`) |
| **Vibrations, Dynamics, Control & Fault Diagnostics** | MATLAB & Simulink |
| **Thermal Balance & Fluid Properties** | EES (Engineering Equation Solver) & CoolProp |
| **3D Structural/Modal FEA & Multiphase Oil-Splash / CHT CFD** | Ansys Mechanical & Ansys Fluent |
| **Nonlinear Contact, Fracture & Manufacturing Process Simulation** | Abaqus/Standard & Abaqus/Explicit |

---

## Engineering Standards & References

* **Gears:** ANSI/AGMA 2001-D04 / ISO 6336, ISO 54 / DIN 780
* **Bearings & Shaft Components:** ISO 281, DIN 6885, DIN 471/472
* **GD&T, Fits & Surface Texture:** ASME Y14.5 / ISO 1101, ISO 286, ISO 1302
* **Joints:** ISO 898-1, VDI 2230 (Bolts), AWS D1.1 / ISO 2553 (Welds)
* **Thermal, Lubrication & Vibration:** ISO/TR 14179, ISO 3448, ISO 20816

---

## Project Roadmap

| Stage | Milestone | Status |
| :---: | :--- | :---: |
| **Stage 0** | Project Charter, Standards Architecture & Ashby Material Selection | `In Progress` |
| **Stage 1** | Gear-Train Kinematics, 3D Forces & AGMA/ISO Gear Rating | `Planned` |
| **Stage 2** | Stepped Shafts, 3D Deflection, Fatigue, Keys & Rolling Bearings | `Planned` |
| **Stage 3** | Parametric 3D CAD, GD&T, ISO Fits & Tolerance Stack-Up | `Planned` |
| **Stage 4** | Thermal Balance, Lubrication & Torsional Vibrations | `Planned` |
| **Stage 5** | Bolted/Welded Joints, Springs, Brakes/Couplings & Control | `Planned` |
| **Stage 6** | 3D Structural/Modal FEA & Oil-Splash / CHT CFD (Ansys) | `Planned` |
| **Stage 7** | Nonlinear Forming/Contact/Fracture (Abaqus), DFMA, DFMEA & Costing | `Planned` |

---

## Repository Structure

```text
Gearbox-Design-and-FEA/
├── README.md                     # Project overview, stack, roadmap & KPIs
├── CHANGELOG.md                  # Engineering revision log (Rev A -> Rev B iterations)
├── docs/
│   ├── RFP_Technical_Specification.md  # Employer/Client RFP & baseline engineering spec
│   └── MASTER_PLAN.md                  # Complete 8-stage self-directed syllabus & deliverables
├── resources/
│   └── README.md                 # Curated textbooks, catalogs, standards & software links
├── calculations/
│   ├── python/                   # AGMA, shaft fatigue/deflection, Monte Carlo, costing
│   ├── matlab/                   # Torsional vibrations, Campbell diagram, Simulink control
│   └── ees_coolprop/             # Oil-sump thermal balance, fin sizing, fluid properties
├── cad/                          # SolidWorks assemblies, STEP files, 2D GD&T drawings, BOM
├── fea_cfd/
│   ├── ansys/                    # Ansys Mechanical & Fluent verification reports/plots
│   └── abaqus/                   # Abaqus nonlinear contact, fracture & forming studies
└── manufacturing/                # Routing sheets, DFMA studies, DFMEA & break-even analysis
```

---

## Resources

A curated index of textbooks, international standards, bearing/seal catalogs, CAD part libraries, and official software documentation is maintained in [resources/README.md](resources/README.md) and at the end of [docs/MASTER_PLAN.md](docs/MASTER_PLAN.md#resources--references).

---

## Author

**Sina Sharifi** — BSc Mechanical Engineering, University of Tehran
