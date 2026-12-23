# Engineering Revision Log

All major design iterations, standard checks, and simulation-driven modifications are tracked here.

---

## Rev 0.2 — Master Plan Synced to RFP & Exact Textbook Editions (2026-12-24)
* Updated [docs/MASTER_PLAN.md](docs/MASTER_PLAN.md) to align every stage directly with `RFP-HRG-15-2026-R0` requirements (4-regime load spectrum, rollback brake, thermal/envelope/mass limits, $25\to 500$/yr break-even).
* Mapped exact chapters and sections from the local library: *Shigley 11th Ed. (2020)* (including Ch. 18–20), *Ashby & Jones — Engineering Materials 1 (3rd Ed.)*, and *Valinezhad Standards Handbook*.
* Updated `.gitignore` to keep local textbook PDFs (`resources/*.pdf`) out of public Git history.

## Rev 0.1 — Baseline RFP & Technical Specification Released (2026-12-24)
* Issued formal industrial RFP and engineering specification ([docs/RFP_Technical_Specification.md](docs/RFP_Technical_Specification.md), `RFP-HRG-15-2026-R0`) defining performance, load spectrum, thermal/lubrication limits, stiffness/vibration targets, and production volume constraints.

## Rev 0.0 — Project Initialization (2026-12-24)
* Initialized repository structure (`docs/`, `calculations/`, `cad/`, `fea_cfd/`, `manufacturing/`).
* Added the 8-stage self-directed engineering master plan ([docs/MASTER_PLAN.md](docs/MASTER_PLAN.md)).
* Configured engineering `.gitignore` for Python, MATLAB, SolidWorks, Ansys, Abaqus, and LaTeX artifacts.
