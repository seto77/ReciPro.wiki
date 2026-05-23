# Built-in Functions

Complete reference of classes and functions available in ReciPro macros.

---

## File class

| Function | Description |
|----------|-------------|
| `File.GetDirectoryPath()` | Show folder-picker dialog, return selected path |
| `File.GetFileName()` | Show file-picker dialog, return selected path |
| `File.GetFileNames()` | Show multi-file-picker dialog, return list of paths |
| `File.ReadCrystalList()` | Load a crystal list file (*.xml) |
| `File.ReadCrystal()` | Load a CIF/AMC crystal file |
| `File.ExportAsCIF()` | Export the current crystal as CIF |
| `File.SaveText()` | Save text data to a file |

---

## Crystal class

| Property | Type | Description |
|----------|------|-------------|
| `Crystal.Name` | string | Crystal name |
| `Crystal.ChemicalFormula` | string | Chemical formula |
| `Crystal.Density` | double | Density (g/cm³) |

---

## CrystalList class

| Function / Property | Description |
|---------------------|-------------|
| `CrystalList.SelectedIndex` | Get/set selected crystal index |
| `CrystalList.Add()` | Append current crystal to list |
| `CrystalList.Replace()` | Replace selected crystal |
| `CrystalList.Delete()` | Delete selected crystal |
| `CrystalList.ClearAll()` | Clear all crystals |
| `CrystalList.MoveUp()` | Move selected crystal up |
| `CrystalList.MoveDown()` | Move selected crystal down |

---

## Direction class

| Function | Description |
|----------|-------------|
| `Direction.Euler(phi, theta, psi)` | Set orientation by Euler angles (radians) |
| `Direction.EulerInDegree(phi, theta, psi)` | Set orientation by Euler angles (degrees) |
| `Direction.EulerInDeg(phi, theta, psi)` | Alias for `EulerInDegree` |
| `Direction.Rotate(ax, ay, az, angle)` | Rotate around arbitrary axis (radians) |
| `Direction.RotateInDeg(ax, ay, az, angle)` | Rotate around arbitrary axis (degrees) |
| `Direction.RotateAroundAxis(u, v, w, angle)` | Rotate around zone axis [uvw] (radians) |
| `Direction.RotateAroundAxisInDeg(u, v, w, angle)` | Rotate around zone axis [uvw] (degrees) |
| `Direction.RotateAroundPlane(h, k, l, angle)` | Rotate around plane normal (hkl) (radians) |
| `Direction.RotateAroundPlaneInDeg(h, k, l, angle)` | Rotate around plane normal (hkl) (degrees) |
| `Direction.ProjectAlongPlane(h, k, l)` | Set plane normal perpendicular to screen |
| `Direction.ProjectAlongAxis(u, v, w)` | Set zone axis perpendicular to screen |

---

## DifSim class

### Window control

`DifSim.Open()` / `DifSim.Close()`

### Wave source

`DifSim.Source_Xray()` / `DifSim.Source_Electron()` / `DifSim.Source_Neutron()`

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `Energy` | double | Energy (keV) |
| `Wavelength` | double | Wavelength (Å) |
| `Thickness` | double | Specimen thickness (nm) |
| `NumberOfDiffractedWaves` | int | Number of Bloch waves |
| `CameraLength2` | double | Camera length (mm) |
| `SkipRendering` | bool | Skip rendering for batch processing |

### Beam mode

`Beam_Parallel()` / `Beam_PrecessionXray()` / `Beam_PrecessionElectron()` / `Beam_Convergence()`

### Calculation mode

`Calc_Excitation()` / `Calc_Kinematical()` / `Calc_Dynamical()`

### Image settings

| Property / Function | Description |
|---------------------|-------------|
| `ImageResolutionInMM` | Resolution (mm/pixel) |
| `ImageResolutionInNMinv` | Resolution (nm⁻¹/pixel) |
| `ImageWidth` / `ImageHeight` | Image size (pixels) |
| `ImageSize(w, h)` | Set image size |

### Detector

| Property | Description |
|----------|-------------|
| `Tau` / `TauInDeg` | Detector tilt angle τ (rad / deg) |
| `Phi` / `PhiInDeg` | Detector rotation axis φ (rad / deg) |
| `Foot(x, y)` | Foot position in pixels |

### Output

| Function | Description |
|----------|-------------|
| `SaveAsPng()` | Save current pattern as PNG |
| `SpotInfo()` | Get spot data as CSV string |

---

## HRTEM class

| Property / Function | Description |
|---------------------|-------------|
| `AccVol` | Accelerating voltage (kV) |
| `NumberOfDiffractedWaves` | Number of Bloch waves |
| `ImageWidth` / `ImageHeight` | Image size (pixels) |
| `ImageResolution` | Resolution (pm/pixel) |
| `Beta` | Illumination semiangle (mrad) |
| `ApertureSemiangle` | Objective aperture (mrad) |
| `ApertureShiftX` / `ApertureShiftY` | Aperture shift (mrad) |
| `OpenAperture` | Aperture open state |
| `Mode_LinearImage()` | Quasi-coherent model |
| `Mode_TCC()` | TCC model |

---

## STEM class

| Property / Function | Description |
|---------------------|-------------|
| `AccVol` | Accelerating voltage (kV) |
| `NumberOfDiffractedWaves` | Number of Bloch waves |
| `ImageWidth` / `ImageHeight` | Image size (pixels) |
| `ImageResolution` | Resolution (pm/pixel) |
| `ConvergenceAngle` | Convergence semiangle (mrad) |
| `DetectorInnerAngle` / `DetectorOuterAngle` | Annular detector range (mrad) |
| `EffectiveSourceSize` | Source size FWHM (pm) |
| `AngularResolution` | Angular step (mrad) |
| `SliceThickness` | Slice thickness for TDS (nm) |
| `DisplayBoth()` | Show elastic + TDS |
| `DisplayElastic()` | Show elastic only |
| `DisplayTDS()` | Show TDS only |

---

## Global functions

| Function | Description |
|----------|-------------|
| `Sleep(ms)` | Wait for specified milliseconds |

---

## See also

- [[20. Macro|en.20. Macro]]
- [[20.2. Examples|en.20.2. Examples]]
