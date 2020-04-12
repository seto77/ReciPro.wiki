ReciPro is a free software with the MIT licence, which provide various crystallographic calculations. 

Now, the author plan to make a manual of Japanese version first and then an English version.
* Japanese version: https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/ReciProManual(ja).pdf
* English version: https://raw.githubusercontent.com/seto77/ReciPro/master/ReciPro/doc/ReciProManual(en).pdf

## Brief introduction
1. Install and run ReciPro
* Access https://github.com/seto77/ReciPro/releases/latest, download ReciProSetup.msi, and execute it.
* ReciPro runs only on 32/64bit Windows system with .Net Framework 4.8 (or higher). For comfortable use, 8GB (or more) memory and 4 (or more) cores CPU would be required. 
2. Select a crystal.
* ReciPro automatically read a crystal database at the startup. 
* The database contains initially ~80 crystals after installation. If you modify the database, it is automatically saved when closing.
* You can import a crystal from the CIF file, or thorough the software "CSManager".
3. Call functions e.g.,
* "Symmetry information" provides information of a space group.
* "Scattering factor" provides a sorted list of crystal planes and their scattering factors.
* "Structure Viewer" draws the three dimensional structure.
* "Stereonet" draws the directions of zone axes / crystal planes on stereonet.
* "Crystal Diffraction" simulates the diffraction pattern.
4. Rotate crystal.
* Crystal orientation can be rotated by mouse operation.
* Specific zone axes / crystal planes can be set by input of uvw / hkl indices. 

## Built-in theories and physical constants 
* Space groups
  * Space group database is built-in, that cover not only standard 230 symbols in "International Tables for Crystallography Vol. A", but also extended 530 symbols with Hall notation. 
  * For the all space groups, ReciPro can provide information about Wykcoff positions and extinction rules.

* Atomic information. 
  * ReciPro contains coefficients for analytical approximation to the elastic atomic scattering factors of electron and X-ray. The coefficients are taken from  "International Tables for Crystallography Vol. C". 
  * Neutron scattering lengths are also available, which are taken from NIST homepage (https://www.nist.gov/ncnr/neutron-scattering-lengths-list).

* Diffraction theory
  * ReciPro simulates a diffraction pattern for monochrome electron beam, X-ray and neutron beam. 
  * For electron diffraction, a dynamic theory using the Bethe method is supported.

## Basic Functions
### Structure Viewer
Use this function to draw a 3-dimentional structure of crystals. Crystal planes, unit cells, or coordination polyhedra are also can be drawn. Details are given in the section on Structure Viewer.

### Stereo Net
Use this function to plot the direction of crystal plane or axis on the stereographic net. Details are given in the section on Stereo Net.

### Diffraction
Click the Single Crystal Diffraction (D) icon or the Powder Diffraction (P) icon to draw electron diffraction spot pattern and Kikuchi line pattern. Details are given in the section on Single crystal Diffraction and Powder Diffraction.

### TEM ID
Use this function to index the electron diffraction patterns which you took by a TEM. Details are given in the section on 
