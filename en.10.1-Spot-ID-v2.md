<!-- nav -->

🌐 **English**  |  [[日本語|ja.10.1 Spot ID v2]]

[[← 10. Spot ID v1|en.10. Spot ID]]  |  [[🏠 Home|Home]]  |  [[12. EBSD simulation →|en.14. EBSD simulation]]

# Spot ID v2

**Spot ID v2** is the enhanced version of [[Spot ID|en.10. Spot ID]] with improved spot detection, fitting algorithms, and a more powerful indexing engine.

![Spot ID v2](cap-en-auto/FormSpotIDV2.png)

---

## File menu


---

## Spot detection and manipulation

![Spot controls](cap-en-auto/FormSpotIDV2.splitContainer1.groupBoxSpot.png)

- **Find spots**: Automatic spot detection with advanced peak-finding using local maxima and background subtraction.
- **Donut filter**: Applies a donut-shaped (annular) filter to enhance ring-shaped diffraction features and suppress the central beam.
- **Delete spot / Clear spots**: Remove individual or all detected spots.
- **Reset range for all spots**: Reset the fitting range for all spots to default.
- **Copy to clipboard**: Copy spot positions and intensities to the clipboard for external analysis.

---

## Indexing panel

![Indexing](cap-en-auto/FormSpotIDV2.splitContainer1.groupBoxIndex.png)

- **Crystal selection**: Choose which crystals from the crystal list to use as candidates for indexing.
- **Search**: Run the indexing algorithm to find the best-matching crystal and zone axis.
- **Tolerance**: Set the acceptable deviation in d-spacing and angle for a match.
- **Results**: The best matches are displayed with crystal name, zone axis [uvw], and individual spot indices (hkl).

---

## Optics panel

![Optics](cap-en-auto/FormSpotIDV2.splitContainer1.panel1.groupBoxOptics.png)

---

## Improvements over v1

- Better noise handling in spot detection.
- More robust fitting algorithms with multiple profile shapes.
- Faster indexing with optimized search algorithms.
- Support for overlapping spots and satellite reflections.

---

[[← 10. Spot ID v1|en.10. Spot ID]]  |  [[🏠 Home|Home]]  |  [[12. EBSD simulation →|en.14. EBSD simulation]]
