# Structure Viewer

**Structure Viewer** draws the selected crystal as a three-dimensional image using OpenGL.

[](https://user-images.githubusercontent.com/44538886/225242717-879da50c-0e84-487f-aace-eb6ed835dcc4.mp4)

---

## Main area

3D crystal structure with light source, crystal axes, and atom legend.

| Operation | Action |
|-----------|--------|
| Left drag | Rotate |
| Centre drag | Translate |
| Right drag/wheel | Zoom |
| Left double-click | Select/deselect atom |
| Ctrl+Right double-click | Toggle perspective/orthogonal |

---

## Menu bar

![Menu bar](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-en/FormStructureViewer.panelTop.menuStrip1.png)

The **Size (W×H)** box at the top right of the window sets the pixel size used when saving or copying the rendered image.

### File menu

![File menu](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-en/FormStructureViewer.panelTop.menuStrip1.saveImageToolStripMenuItem.png)

Save image, copy to clipboard (Ctrl+Shift+C), save movie (MP4).

### Tool menu

![Tool menu](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-en/FormStructureViewer.panelTop.menuStrip1.toolToolStripMenuItem.png)

---

## Tab menu

### Bounds

![Bounds tab](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-en/FormStructureViewer.splitContainer1.tabControl.tabPageBounds.png)

Drawing range by unit cell or crystal planes. Bound planes, clipping, hide atoms.

### Atoms

![Atoms tab](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-en/FormStructureViewer.splitContainer1.tabControl.tabPageAtom.png)

Coordinates, element, occupancy, radius, colour, material. **Apply to same elements**.

### Bonds (& Polyhedra)

![Bonds tab](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-en/FormStructureViewer.splitContainer1.tabControl.tabPageBond.png)

Bond length thresholds, polyhedron display, edges.

### Unit Cell

![Unit Cell tab](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-en/FormStructureViewer.splitContainer1.tabControl.tabPageUnitCell.png)

Translation, cell planes, edges.

### Lattice Plane

![Lattice Plane tab](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-en/FormStructureViewer.splitContainer1.tabControl.tabPageLatticePlane.png)

Miller index specification with crystallographic equivalents.

### Coordinates

![Coordinates tab](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-en/FormStructureViewer.splitContainer1.tabControl.tabPageCoordinateInformation.png)

Coordination table and graph around target atom.

### Information

![Information tab](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-en/FormStructureViewer.splitContainer1.tabControl.tabPageInformation.png)

Performance log and atom information.

### Projection

![Projection tab](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-en/FormStructureViewer.splitContainer1.tabControl.tabPageProjection.png)

Projection mode (orthographic/perspective), depth fading, rendering quality, transparency mode.

### Misc.

![Misc tab](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-en/FormStructureViewer.splitContainer1.tabControl.tabPageMisc.png)

Accessory panel size, label settings, bonded atoms outside boundaries.

### Symmetry Elements

The **Symmetry Elements** tab draws the space-group symmetry operators directly onto the 3D model (toggle with the **Symmetry Elements** toolbar button). Each class of element can be shown/hidden independently:

- **Rotation axes** and **screw axes**
- **Mirror planes** and **glide planes**
- **Inversion centres** and **rotoinversion axes**

For each class you can adjust the symbol size, line width, and colour.

---

## Toolbar

![Toolbar](https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/cap-en/FormStructureViewer.toolStrip1.png)

| Button | Description |
|--------|-------------|
| Crystal Axes | Show axis orientation (size = lattice constant) |
| Light direction | Set light direction |
| Legend | Atom legend |
| Like Vesta | Vesta-style appearance |
| Reset rotation | Return to the initial orientation |
| Atom / Label | Toggle atom objects / atom labels |
| Unit cell | Toggle unit-cell edges |
| Symmetry Elements | Toggle the symmetry-element overlay (see above) |
