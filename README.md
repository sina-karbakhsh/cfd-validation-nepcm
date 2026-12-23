# NEPCM Slurry Heat Transfer: CFD Validation and Surrogate Modelling Overview

> **Research Status:** Pre-submission overview. Numerical validation against the 2019 benchmark study is complete. An extended parametric CFD and machine-learning surrogate modelling study is currently in preparation for submission to a Q1 peer-reviewed journal; raw datasets, trained models, solver setups, and analysis scripts are withheld pending peer review and publication.

---

## Scope

This repository summarises a computational heat-transfer and machine-learning surrogate modelling project on two-dimensional, steady, laminar forced convection of a water / *n*-octadecane nano-encapsulated phase change material (NEPCM) slurry over a heated backward-facing step.

---

## Completed Benchmark Validation

The baseline numerical model was implemented in **ANSYS Fluent 2024 R2** (double precision) using compiled C user-defined functions (UDFs) for temperature-dependent effective thermophysical properties of the homogeneous single-phase NEPCM slurry. Numerical validation was completed against the 2019 benchmark study of Kharati-Koopaee and Ghaedi, comparing convective heat-transfer coefficient behaviour across three NEPCM particle volume fractions ($c = 0.1, 0.2, 0.3$) alongside grid-independence verification.

**Benchmark Reference:**

- Kharati-Koopaee, M., & Ghaedi, A. (2019). *Effects of step height and particle diameter on the heat transfer and fluid flow of water-nanoencapsulated phase change material over the backward step.*

---

## Extended Pre-Submission Research Framework

Building on the validated single-phase NEPCM solver, the framework was extended to a parametric finite-volume simulation campaign coupled with Python (`scikit-learn`) machine-learning surrogate modelling, uncertainty quantification, and sensitivity analysis.

| Component | High-Level Scope |
| --- | --- |
| **CFD Solver & Physics** | ANSYS Fluent 2024 R2 (2D double precision), steady laminar flow, compiled C thermophysical-property UDFs |
| **CFD Campaign** | 207 finite-volume CFD simulations spanning verification, benchmark validation, and the extended parametric design space |
| **Primary Surrogate Models** | Gaussian process regression (GPR) and Proper Orthogonal Decomposition–Gaussian process (POD–GP) profile surrogates |
| **Baseline Models** | Quadratic ridge regression and decision-tree ensemble baselines |
| **UQ & Sensitivity Analysis** | Predictive uncertainty quantification and global sensitivity analysis |

### Workflow Overview

1. **Benchmark Validation & Grid Verification:** Implementation of compiled C thermophysical-property UDFs in ANSYS Fluent 2024 R2, mesh-independence verification, and validation against Kharati-Koopaee and Ghaedi (2019).
2. **Extended CFD Campaign:** Execution of the full 207-run finite-volume campaign covering verification, validation, and the extended parametric study space.
3. **Surrogate Modelling, UQ & Sensitivity Analysis:** Training and evaluation of GPR and POD–GP surrogate models against quadratic ridge regression and decision-tree ensemble baselines, paired with predictive uncertainty quantification and global sensitivity analysis.
4. **Pre-Publication Archival:** Preparation of the manuscript, reproducibility documentation, and archival records for peer review.

---

## Data and Code Availability Statement

In accordance with pre-publication embargo requirements prior to peer review, all CFD datasets, solver case/journal files, trained surrogate models, analysis scripts, and unpublished results are withheld from public release until publication. Public archival links will be added to this repository following peer review and publication.

---

## License

This overview repository is released under the [MIT License](LICENSE).
