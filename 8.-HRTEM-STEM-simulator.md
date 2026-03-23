# HRTEM / STEM Simulator

**HRTEM simulation** simulates TEM lattice fringe images. Click **Simulate image** to run.

![HRTEM/STEM Simulator](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-en/FormImageSimulator.png)

[HRTEM simulation](https://user-images.githubusercontent.com/44538886/224967658-41df6d2c-1247-4c45-84e8-210b8e5bb263.mp4)

---

## File menu

![File menu](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-en/FormImageSimulator.menuStrip1.fileToolStripMenuItem.png)

### Help menu

![Help menu](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-en/FormImageSimulator.menuStrip1.helpToolStripMenuItem.png)

---

## Image mode / Sample property

![Image mode](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-en/FormImageSimulator.splitContainer1.flowLayoutPanelModeSelection.groupBoxImageMode.png)

HRTEM, Potential, or STEM.

![Sample property](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-en/FormImageSimulator.splitContainer1.flowLayoutPanelModeSelection.groupBoxSampleProperty.png)

---

## Optical property

### TEM conditions

![TEM conditions](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-en/FormImageSimulator.splitContainer1.groupBoxOpticalProperty.groupBoxTEMConditions.png)

Acc. voltage, defocus (Scherzer shown).

### HRTEM option (Inherent / Lens function / Aperture)

![HRTEM option 1](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-en/FormImageSimulator.splitContainer1.groupBoxOpticalProperty.groupBoxHREMoption1.png)

Cs, Cc, beta, delta-E, PCTF, spatial/temporal coherence envelopes, objective aperture.

### STEM option (Convergence / Detector)

![STEM option 1](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-en/FormImageSimulator.splitContainer1.groupBoxOpticalProperty.groupBoxSTEMoption1.png)

---

## Simulation property

### HRTEM simulation options

![HRTEM option 2](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-en/FormImageSimulator.splitContainer1.groupBoxSimulation.panelModeOptions.groupBoxHREMoption2.png)

Max Bloch waves, image pixels/resolution, partial coherence (quasi-coherent / TCC), Single/Serial mode.

### STEM simulation options

![STEM option 2](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-en/FormImageSimulator.splitContainer1.groupBoxSimulation.panelModeOptions.groupBoxSTEMoption2.png)

### Potential options

![Potential option](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-en/FormImageSimulator.splitContainer1.groupBoxSimulation.panelModeOptions.groupBoxPotentialOption.png)

### Image property

![Image property](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-en/FormImageSimulator.splitContainer1.groupBoxSimulation.panelModeOptions.panelImageProperties.groupBoxImageProperty.png)

### Diffracted waves

![Diffracted waves](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-en/FormImageSimulator.splitContainer1.groupBoxSimulation.panelModeOptions.panelImageProperties.groupBoxDiffractedWaves.png)

---

## Simulate

![Simulation actions](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-en/FormImageSimulator.splitContainer1.panelSimulationActions.png)

---

## Display settings

### Adjust

![Adjust](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-en/FormImageSimulator.splitContainer1.panelDisplaySettings.groupBoxAdjust.png)

Min/Max brightness, colour scale, Gaussian blur.

### Normalization

![Normalization](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-en/FormImageSimulator.splitContainer1.panelDisplaySettings.groupBoxNormalization.png)

### Display options

![Display options](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-en/FormImageSimulator.splitContainer1.panelDisplaySettings.groupBoxDisplay.png)

Label (thickness/defocus), scale bar, unit cell overlay.

### STEM display option

![STEM option 3](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-en/FormImageSimulator.splitContainer1.panelDisplaySettings.groupBoxSTEMoption3.png)

---

## STEM simulation

[](https://user-images.githubusercontent.com/44538886/225196071-ff81d19f-ef3b-4238-a7aa-0804203b0f13.mp4)

Computation depends on: convergence angle, Bloch wave count, angular resolution.

| Detector | Contribution |
|----------|-------------|
| BF, ABF | Elastic |
| LAADF, HAADF | Inelastic (TDS) |

> Set temperature factors non-zero for TDS (B = 0.5 A^2 if unsure). HAADF intensity ~ Z^2.

[Comparison: Dr. Probe vs ReciPro](https://github.com/seto77/ReciPro/files/10976084/ComparisonSTEMsimulations.pdf)
![STEM comparison](https://user-images.githubusercontent.com/44538886/225209007-2c39080d-d402-4d39-8178-836bd5abee67.png)
