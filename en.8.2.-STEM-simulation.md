# STEM Simulation

Simulates scanning transmission electron microscopy images using the Bloch-wave method.

---

## Overview

A convergent electron beam is scanned across the specimen. Transmitted and scattered electrons are collected by annular detectors. ReciPro computes both elastic and thermal diffuse scattering (TDS) contributions.

---

## Computational cost

| Factor | Impact |
|--------|--------|
| Convergence angle | Larger → more CBED disk overlap → higher cost |
| Bloch waves | Eigenvalue problem scales as N³ |
| Angular resolution | Finer → more accurate but cost scales as N² |
| Image pixels | Linear scaling |

---

## Detector types

| Detector | Angle range | Main contribution | Contrast |
|----------|-------------|-------------------|----------|
| **BF** | 0 – convergence angle | Elastic | Phase contrast |
| **ABF** | Inner part of convergence angle | Elastic | Light-element sensitive |
| **LAADF** | Just outside convergence angle | Elastic + TDS | Strain sensitive |
| **HAADF** | Well outside convergence angle | TDS (inelastic) | Z-contrast (~Z²) |

---

## STEM-specific parameters

| Parameter | Description | Typical |
|-----------|-------------|---------|
| **Convergence angle** | Beam semiangle (mrad) | 15–25 |
| **Detector inner/outer angle** | Annular detector range (mrad) | BF: 0/15, HAADF: 50–80/200 |
| **Effective source size** | FWHM (pm) | 50–100 |
| **Slice thickness** | For TDS calculation (nm) | — |
| **Angular resolution** | Angular step (mrad) | 1–3 |

---

## Display modes

**Elastic only** / **TDS only** / **Both**

---

## Temperature factor

> **Important**: For HAADF-STEM, atoms must have a non-zero isotropic temperature factor (Debye-Waller factor). If unknown, set B = 0.5 Å². Zero B gives zero TDS intensity.

---

## See also

- [[8. HRTEM/STEM simulator|en.8. HRTEM/STEM simulator]]
- [[8.1. HRTEM simulation|en.8.1. HRTEM simulation]]
- [[8.3. Potential simulation|en.8.3. Potential simulation]]
