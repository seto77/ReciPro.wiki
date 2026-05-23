# Crystal Diffraction (Diffraction Simulator)

**Crystal Diffraction** simulates single-crystal X-ray and electron diffraction patterns.

![Diffraction Simulator](cap-en-auto/FormDiffractionSimulator.png)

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

![File menu](cap-en-manual/FormDiffractionSimulator.toolStripContainer1.menuStrip1.fileToolStripMenuItem.png)

### Preset

![Preset menu](cap-en-manual/FormDiffractionSimulator.toolStripContainer1.menuStrip1.presetToolStripMenuItem.png)

---

## Toolbar

![Toolbar](cap-en-auto/FormDiffractionSimulator.toolStripContainer1.toolStrip3.png)

Spots, Kikuchi lines, Debye rings, Scale, label options (Index/d/Distance/Excit.Err/|Fg|).

---

## Monitor / Detector geometry

### Monitor

![Monitor](cap-en-auto/FormDiffractionSimulator.toolStripContainer1.flowLayoutPanel6.groupBoxMonitor.png)

Resolution, image **Size (W×H)**, *set centre* / *fix centre*, and **Horizontal flip / Vertical flip / Negative image** of the pattern. Tick **Reciprocal space** to draw the Ewald sphere and reciprocal-lattice vectors.

### Misc

![Misc](cap-en-auto/FormDiffractionSimulator.toolStripContainer1.flowLayoutPanel6.panelDetectorAndMisc.groupBoxMisc.png)

Includes the rotation-sensitivity slider and the **TEM holder simulation** button (see below).

### TEM holder simulation

Opens a window that links the diffraction pattern to a double-tilt (or rotation) **TEM holder**: set the holder tilt angles and the pattern/orientation updates accordingly, and the reachable orientations can be shown on a stereonet. Added in v4.914.

### Detector geometry

![Detector geometry](cap-en-auto/FormDiffractionSimulator.toolStripContainer1.flowLayoutPanel6.panelDetectorAndMisc.groupBoxDetectorGeometry.png)

---

## Tab menu

### General

![General tab](cap-en-auto/FormDiffractionSimulator.toolStripContainer1.panelMain.tabControl.tabPageGeneral.png)

### Kikuchi lines

![Kikuchi tab](cap-en-auto/FormDiffractionSimulator.toolStripContainer1.panelMain.tabControl.tabPageKikuchi.png)

Toggle from toolbar; set threshold, colour, labels.

### Debye rings

![Debye tab](cap-en-auto/FormDiffractionSimulator.toolStripContainer1.panelMain.tabControl.tabPageDebye.png)

### Scale

![Scale tab](cap-en-auto/FormDiffractionSimulator.toolStripContainer1.panelMain.tabControl.tabPageScale.png)

---

## Spot property

### Wave Length

![Wave Length](cap-en-auto/FormDiffractionSimulator.groupBoxSpotProperty.panelSimulationOptions.flowLayoutPanelWaveLength.png)

X-ray (characteristic/synchrotron), Electron, Neutron. Set energy or wavelength.

### Incident beam mode

![Beam mode](cap-en-auto/FormDiffractionSimulator.groupBoxSpotProperty.panelSimulationOptions.flowLayoutPanelBeamMode.png)

**Parallel**, **Precession** (PED), **Convergence** (CBED)

### Intensity calculation

![Intensity](cap-en-auto/FormDiffractionSimulator.groupBoxSpotProperty.panelSimulationOptions.flowLayoutPanelIntensity.png)

- Only excitation error
- Kinematical & excitation error
- Dynamical theory (Bloch wave, electron only)

### Appearance

![Appearance](cap-en-auto/FormDiffractionSimulator.groupBoxSpotProperty.panelSimulationOptions.flowLayoutPanelAppearance.png)

Solid sphere or Gaussian. Opacity, radius, brightness, colour scale.

### Bloch wave parameters

![Bethe parameters](cap-en-auto/FormDiffractionSimulator.groupBoxSpotProperty.panelSimulationOptions.flowLayoutPanelBethe.png)

Number of waves, sample thickness.

### PED parameters

![PED parameters](cap-en-auto/FormDiffractionSimulator.groupBoxSpotProperty.panelSimulationOptions.flowLayoutPanelPED.png)

Semi-angle and step.

---

## Detector geometry (detailed)

### Detector geometry settings

![Detector geometry settings](cap-en-auto/FormDiffractionSimulatorGeometry.panelDetectorGeometry.png)

### Detector area and overlapped image

![Detector area](cap-en-auto/FormDiffractionSimulatorGeometry.panelDetectorAreaAndOverlappedImage.png)

See [[Appendix A2. Detector Coordinate System|en.Appendix A2. Detector Coordinate System]].

---

## Diffraction spot information

Detailed Bethe dynamical theory spot data with schematic.
