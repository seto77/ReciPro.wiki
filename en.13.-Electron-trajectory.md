# Electron Trajectory

**Trajectory Simulator** computes electron trajectories inside a sample by the **Monte-Carlo method**: incident electrons undergo elastic and inelastic scattering, and the resulting distributions of backscattered electrons (direction, energy, penetration depth) are accumulated. These distributions also feed the angular/energy/depth weighting used by the [[14. EBSD simulation|en.14. EBSD simulation]].

![Electron Trajectory](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-en/FormTrajectory.png)

---

## Calculation Conditions

![Calculation Conditions](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-en/FormTrajectory.panelCalculationConditions.png)

Beam energy, number of incident electrons, sample/material, and other Monte-Carlo parameters.

---

## Stereonet Options

![Stereonet Options](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-en/FormTrajectory.panelStereonetOptions.png)

Display options for the angular distribution drawn on the stereographic projection.

---

## Statistics

![Statistics](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-en/FormTrajectory.groupBoxStatistics.png)

Summary of the run (backscatter yield, mean free path, penetration depth, etc.).

---

## Direction Distribution

![Direction Distribution](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-en/FormTrajectory.groupBoxDirectionDistribution.png)

Angular distribution of the backscattered electrons.

---

## Profiles

![Profiles](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-en/FormTrajectory.flowLayoutPanelProfiles.png)

Depth and energy profiles of the simulated electrons.

### Energy Distribution

![Energy Distribution](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-en/FormTrajectory.flowLayoutPanelProfiles.groupBoxEnergyDistribution.png)
