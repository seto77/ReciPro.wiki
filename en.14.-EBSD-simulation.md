# EBSD Simulation

**EBSD Simulator** simulates electron backscatter diffraction (EBSD) patterns. A dynamical (Bloch-wave) **master pattern** is computed for the crystal and projected onto the detector for the current crystal orientation, optionally weighted by the Monte-Carlo angular/energy/depth distribution of backscattered electrons.

![EBSD Simulator](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-en/FormEBSD.png)

The window has three columns: simulation settings (left), the EBSD pattern (centre), and the master pattern (right).

---

## SEM & sample conditions

- **Energy** (keV) / wavelength of the incident beam
- **Sample tilt** (typically 70°)

A 3D view shows the sample, detector, and reference directions; the buttons **Bird's-Eye View**, **Surface Normal**, **X Axis (Rotation Axis)** and **Z Axis (beam direction)** snap the view to standard directions.

---

## Detector geometry

- **Detector tilt** and **radius**
- **Detector centre** position (Y, Z)

---

## Master pattern

The master pattern is the orientation-independent backscatter intensity over the sphere of directions.

- **Build Master Pattern** computes it using the dynamical theory.
- **Dynamical simulation parameters** — number of diffracted (Bloch) waves, **Grid** size, energy range and step, sample **thickness**/depth range, an optional non-local absorption model, and **Include TDS background intensities** (thermal diffuse scattering).
- The result can be displayed as a 2D **hemisphere** projection or a 3D sphere (with crystal-axis labels), with adjustable Min/Max, polarity and colour scale; **View Along** projects along a chosen axis.

---

## EBSD pattern

The centre panel shows the EBSD (Kikuchi-band) pattern for the current orientation.

- **Show Dynamical EBSD Pattern (Master Pattern Required)** projects the built master pattern onto the detector.
- **Show overlays / Show Kikuchi lines** draw band overlays and indices.
- **Output parameters** — **Show image with BSE angular/energy distributions** weights the pattern by the Monte-Carlo backscattered-electron distribution; energy, depth, brightness, polarity and colour can be set.
- **Copy** copies the pattern to the clipboard.

---

## See also

- [[13. Electron trajectory|en.13. Electron trajectory]] — Monte-Carlo electron-trajectory / BSE simulation used for the angular/energy/depth weighting.
- [[7. Diffraction simulator|en.7. Diffraction simulator]] — dynamical (Bloch-wave) electron diffraction.
