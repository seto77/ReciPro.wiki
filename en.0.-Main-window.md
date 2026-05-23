# Main Window

When ReciPro launches, the main window appears. From this window you select the crystal, control its rotation, and invoke various functions.

![Main Window](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-en/FormMain.png)

| Area | Location | Description |
|------|----------|-------------|
| **File menu** | Top | File operations, options, help |
| **Rotation control** | Left | View/set crystal orientation |
| **Crystal List** | Upper centre | Select and manage crystals |
| **Crystal Information** | Lower centre | Edit lattice parameters, symmetry, atoms |
| **Functions** | Right | Launch simulation/analysis windows |

---

## Functions panel

The vertical button strip on the right launches the analysis and simulation windows (see the [Functions](#functions) table below).

![Functions panel](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-en/FormMain.toolStripContainer1.toolStrip1.png)

---

## File menu

### File

![File menu](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-en/FormMain.toolStripContainer1.menuStrip1.fileToolStripMenuItem.png)

| Menu item | Description |
|-----------|-------------|
| Read crystal list (as new list) | Load a crystal list file (*.xml), replacing the current list |
| Read crystal list (and add) | Append to the current list |
| Read initial crystal list | Reload the default crystal list |
| Save crystal list | Save the current crystal list |
| Export selected crystal to CIF | Save in CIF format |
| Clear crystal list | Remove all crystals |
| Exit | Close the application |

### Option

![Option menu](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-en/FormMain.toolStripContainer1.menuStrip1.optionToolStripMenuItem.png)

| Menu item | Description |
|-----------|-------------|
| Show Tooltips | Toggle tooltip display |
| Use Miller-Bravais (hkil) index | Use 4-index notation for trigonal/hexagonal systems throughout the app |
| Reset registry settings on exit (effective after restart) | Reset settings on next restart |
| Disable Crystallography.Native library (requires restart) | Fall back to managed code if the native (C++) library fails to load |
| Disable all OpenGL rendering (requires restart) | For older GPUs / remote desktop |
| Disable OpenGL text rendering (requires restart) | Workaround for text-rendering issues on some GPUs |
| Use MKL Library | Use Intel MKL for numerical routines |
| Dark mode | Switch between light and dark colour themes |
| Powder diffraction function (under development) | Enable the polycrystalline (powder) diffraction window |
| Capture GUI Components… | Developer tool for saving GUI screenshots |

> **Miller–Bravais index** — enabling **Option ▸ Use Miller-Bravais (hkil) index** switches plane indices to 4-index *hkil* notation for trigonal/hexagonal crystals throughout the program.

### Help

![Help menu](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-en/FormMain.toolStripContainer1.menuStrip1.helpToolStripMenuItem.png)

Check for updates, hints, version history, license, GitHub repository, bug/feature reports, and online help — **Help (Web)** and **Help (Wiki)**. Language is switched from the separate **Language** menu (English/Japanese, requires restart).

### Language

![Language menu](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-en/FormMain.toolStripContainer1.menuStrip1.languageToolStripMenuItem.png)

### Macro

![Macro menu](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-en/FormMain.toolStripContainer1.menuStrip1.macroToolStripMenuItem.png)

---

## Rotation control

![Rotation control panel](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-en/FormMain.toolStripContainer1.panel1.png)

### Current direction

![Current direction](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-en/FormMain.toolStripContainer1.panel1.groupBoxCurrentDirection.png)

Shows crystal orientation. Drag to rotate. Axes: red = *a*, green = *b*, blue = *c*.

### Reset rotation
Resets to initial: *c*-axis perpendicular to screen, *b*-axis upward.

### Zone axis
Displays closest zone axis to screen normal (e.g., *u*+*v*+*w* < 30).

### Euler angles (Z-X-Z)
- **Psi**: Z-axis rotation, **Theta**: X-axis rotation, **Phi**: Z-axis rotation
- See [[3. Rotation Geometry|en.3. Rotation Geometry]] and [[Appendix A1. Coordinate System|en.Appendix A1. Coordinate System]].

### Arrow buttons / Animation

![Arrow buttons](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-en/FormMain.toolStripContainer1.panel1.groupBoxArrows.png)

Rotate by angle Step. Check Animation for continuous rotation.

### Project along...

![Project along](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-en/FormMain.toolStripContainer1.panel1.groupBoxProjectAlong.png)

Align a zone axis [*uvw*] or crystal plane (*hkl*) perpendicular to the screen.

---

## Crystal List

![Crystal List](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-en/FormMain.toolStripContainer1.splitContainer.groupBoxCrystalList.png)

~80 crystals in default installation. Select to view details and set for calculations.

![Crystal edit buttons](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-en/FormMain.toolStripContainer1.splitContainer.flowLayoutPanelCrystalEdit.png)

| Button | Action |
|--------|--------|
| Up / Down | Reorder |
| Duplicate | Copy the selected crystal |
| Delete / All clear | Remove crystals |
| Add / Replace | Add to list or replace the selected entry |

---

## Crystal Information

![Crystal Information](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-en/FormMain.toolStripContainer1.splitContainer.groupBoxCrystalInformation.png)

Edit lattice parameters, symmetry, and atoms. Drag & drop CIF/AMC files.

> **Important**: Press **Add** or **Replace** to save changes.

![Crystal Control](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-en/FormMain.toolStripContainer1.splitContainer.groupBoxCrystalInformation.crystalControl.png)

### Basic Info tab

![Basic Info](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-en/FormMain.toolStripContainer1.splitContainer.groupBoxCrystalInformation.crystalControl.tabControl.tabPageBasicInfo.png)

### Atom tab

![Atom](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-en/FormMain.toolStripContainer1.splitContainer.groupBoxCrystalInformation.crystalControl.tabControl.tabPageAtom.png)

### Reference tab

![Reference](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-en/FormMain.toolStripContainer1.splitContainer.groupBoxCrystalInformation.crystalControl.tabControl.tabPageReference.png)

### EOS tab

![EOS](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-en/FormMain.toolStripContainer1.splitContainer.groupBoxCrystalInformation.crystalControl.tabControl.tabPageEOS.png)

### Elasticity tab

![Elasticity](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-en/FormMain.toolStripContainer1.splitContainer.groupBoxCrystalInformation.crystalControl.tabControl.tabPageElasticity.png)

---

## Functions

| Button | Description | Details |
|--------|-------------|---------|
| Crystal Database | Search and import crystals from the bundled / online databases | [[1. Crystal database|en.1. Crystal database]] |
| Symmetry Information | Space-group info and ITC Vol. A symmetry diagrams | [[11. Symmetry information|en.11. Symmetry information]] |
| Scattering Factor | Crystal planes & structure factors | [[12. Scattering factor|en.12. Scattering factor]] |
| Rotation Geometry | 3D rotation matrix / goniometer angles | [[3. Rotation Geometry|en.3. Rotation Geometry]] |
| Structure Viewer | 3D crystal structure | [[5. Structure viewer|en.5. Structure viewer]] |
| Stereonet | Stereographic projection | [[6. Stereonet|en.6. Stereonet]] |
| Diffraction Simulator | Single-crystal X-ray / electron diffraction | [[7. Diffraction simulator|en.7. Diffraction simulator]] |
| Trajectory Simulator | Monte-Carlo electron-trajectory simulation | [[13. Electron trajectory|en.13. Electron trajectory]] |
| HRTEM/STEM Simulator | HRTEM / STEM image simulation | [[8. HRTEM/STEM simulator|en.8. HRTEM/STEM simulator]] |
| Spot ID v1 | SAED pattern indexing (formerly "TEM ID") | [[9. TEM ID|en.9. TEM ID]] |
| Spot ID v2 | Spot detection & indexing | [[10.1 Spot ID v2|en.10.1 Spot ID v2]] |
| EBSD Simulator | EBSD pattern simulation | [[14. EBSD simulation|en.14. EBSD simulation]] |
| Powder Diffraction | Polycrystalline (powder) diffraction — enable via **Option ▸ Powder diffraction function** | - |

> **Right-click a crystal** in the Crystal List for a context menu: *Rename*, *Export as CIF*, *Duplicate*, *Delete*.
