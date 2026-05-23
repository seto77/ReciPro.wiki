# Crystal Diffraction (Diffraction Simulator)

**Crystal Diffraction** simulates single-crystal X-ray and electron diffraction patterns.

![Diffraction Simulator](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-en/FormDiffractionSimulator.png)

[](https://user-images.githubusercontent.com/44538886/225580329-849f129b-a4c1-485f-9ae3-b64509b5b415.mp4)

---

## Main area

| Operation | Action |
|-----------|--------|
| Left drag | Rotate |
| Centre drag | Translate |
| Right drag | Zoom in |
| Right click | Zoom out |
| Left double-click | Spot details |

---

## File menu

![File menu](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-en/FormDiffractionSimulator.toolStripContainer1.menuStrip1.fileToolStripMenuItem.png)

### Preset

![Preset menu](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-en/FormDiffractionSimulator.toolStripContainer1.menuStrip1.presetToolStripMenuItem.png)

---

## Toolbar

![Toolbar](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-en/FormDiffractionSimulator.toolStripContainer1.toolStrip3.png)

Spots, Kikuchi lines, Debye rings, Scale, label options (Index/d/Distance/Excit.Err/|Fg|).

---

## Monitor / Detector geometry

### Monitor

![Monitor](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-en/FormDiffractionSimulator.toolStripContainer1.flowLayoutPanel6.groupBoxMonitor.png)

Resolution, image **Size (W×H)**, *set centre* / *fix centre*, and **Horizontal flip / Vertical flip / Negative image** of the pattern. Tick **Reciprocal space** to draw the Ewald sphere and reciprocal-lattice vectors.

### Misc

![Misc](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-en/FormDiffractionSimulator.toolStripContainer1.flowLayoutPanel6.panelDetectorAndMisc.groupBoxMisc.png)

Includes the rotation-sensitivity slider and the **TEM holder simulation** button (see below).

### TEM holder simulation

Opens a window that links the diffraction pattern to a double-tilt (or rotation) **TEM holder**: set the holder tilt angles and the pattern/orientation updates accordingly, and the reachable orientations can be shown on a stereonet. Added in v4.914.

### Detector geometry

![Detector geometry](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-en/FormDiffractionSimulator.toolStripContainer1.flowLayoutPanel6.panelDetectorAndMisc.groupBoxDetectorGeometry.png)

---

## Tab menu

### General

![General tab](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-en/FormDiffractionSimulator.toolStripContainer1.panelMain.tabControl.tabPageGeneral.png)

### Kikuchi lines

![Kikuchi tab](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-en/FormDiffractionSimulator.toolStripContainer1.panelMain.tabControl.tabPageKikuchi.png)

Toggle from toolbar; set threshold, colour, labels.

### Debye rings

![Debye tab](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-en/FormDiffractionSimulator.toolStripContainer1.panelMain.tabControl.tabPageDebye.png)

### Scale

![Scale tab](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-en/FormDiffractionSimulator.toolStripContainer1.panelMain.tabControl.tabPageScale.png)

---

## Spot property

### Wave Length

![Wave Length](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-en/FormDiffractionSimulator.groupBoxSpotProperty.panelSimulationOptions.flowLayoutPanelWaveLength.png)

X-ray (characteristic/synchrotron), Electron, Neutron. Set energy or wavelength.

### Incident beam mode

![Beam mode](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-en/FormDiffractionSimulator.groupBoxSpotProperty.panelSimulationOptions.flowLayoutPanelBeamMode.png)

**Parallel**, **Precession** (PED), **Convergence** (CBED)

### Intensity calculation

![Intensity](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-en/FormDiffractionSimulator.groupBoxSpotProperty.panelSimulationOptions.flowLayoutPanelIntensity.png)

- Only excitation error
- Kinematical & excitation error
- Dynamical theory (Bloch wave, electron only)

### Appearance

![Appearance](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-en/FormDiffractionSimulator.groupBoxSpotProperty.panelSimulationOptions.flowLayoutPanelAppearance.png)

Solid sphere or Gaussian. Opacity, radius, brightness, colour scale.

### Bloch wave parameters

![Bethe parameters](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-en/FormDiffractionSimulator.groupBoxSpotProperty.panelSimulationOptions.flowLayoutPanelBethe.png)

Number of waves, sample thickness.

### PED parameters

![PED parameters](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-en/FormDiffractionSimulator.groupBoxSpotProperty.panelSimulationOptions.flowLayoutPanelPED.png)

Semi-angle and step.

---

## Detector geometry (detailed)

### Detector geometry settings

![Detector geometry settings](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-en/FormDiffractionSimulatorGeometry.panelDetectorGeometry.png)

### Detector area and overlapped image

![Detector area](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-en/FormDiffractionSimulatorGeometry.panelDetectorAreaAndOverlappedImage.png)

See [[Appendix A2. Detector Coordinate System|en.Appendix A2. Detector Coordinate System]].

---

## Diffraction spot information

Detailed Bethe dynamical theory spot data with schematic.
