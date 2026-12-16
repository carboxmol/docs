# CarboxMol 3D Workbench & WebGL Studio

**Interactive Macromolecular Crystallography Visualization, Coordinate Editing & Real-Space Inspection**

---

## 1. Introduction to the Workbench

The **CarboxMol Workbench** provides a high-performance, WebGL-accelerated 3D environment engineered specifically for structural biology, macromolecular crystallography, and cryo-EM model inspection. It runs directly in any modern browser and as an installable Progressive Web Application (PWA) at [https://carboxmol.github.io/studio.html](https://carboxmol.github.io/studio.html) across desktop, tablet, and mobile devices.

### Primary Architecture
* **Hardware-Accelerated WebGL Engine:** Capable of rendering complex assemblies (>100,000 atoms) at 60 FPS using instanced geometry and optimized GLSL shaders.
* **Dual Projection Modes:** Instant toggling between Perspective projection (for structural exploration and presentation) and Orthographic projection (for precise geometric alignment and crystallographic measurements).
* **Progressive Web App (PWA):** Fully functional offline with client-side caching of coordinate parsers, color palettes, and shader pipelines.
* **Local File System Integration:** Direct drag-and-drop loading of `.pdb`, `.cif`, `.mmcif`, `.ccp4`, `.mrc`, and `.cxl` files with zero server round-trips.

---

## 2. Rendering Representations

CarboxMol Studio supports multiple simultaneous representation modes that can be targeted to specific chains, residues, or atom selections:

| Representation | Rendering Target | Primary Use Case |
| :--- | :--- | :--- |
| **Crystallographic Sticks & Double Bonds** | Slender `0.11 Å` sticks with parallel twin double bonds (`C=O`, carboxylates, aromatics) | High-clarity active-site and backbone inspection against electron density |
| **Solvent Waters (`HOH`)** | Glossy 3D rose-pink spheres (`#f25c93`, `0.28 Å`) | Direct verification of crystallographic water cages inside $2mF_o - DF_c$ peaks |
| **Space Group Symmetry Mates (`I`)** | Real-time crystal mates from 65 chiral Sohncke space groups & `REMARK 290` | Crystal packing contacts and symmetry-related density interpretation |
| **Orthogonal Chicken-Wire (`G`)** | 2× Catmull-Rom refined `XY/YZ/XZ` `GL_LINES` (`~0.21 Å` grid) + `3D Mesh` toggle | High-clarity real-space validation against experimental diffraction data |
| **Ball-and-Stick Ligands** | Glossy 3D ligand spheres (`0.30 Å`) & cylinders (`0.15 Å`) against slender protein sticks | Immediate visual separation of bound sugars, drugs, and cofactors |
| **Cartoon Ribbons (`M`)** | Backbone C$\alpha$ trace with $\alpha$-helix cylinders and $\beta$-sheet arrows | Global protein fold and topology visualization |
| **CPK Spheres & Wireframe** | Full van der Waals spheres and lightweight line vectors | Steric clash detection and rapid whole-structure inspection |

---

## 3. Viewport Controls & Navigation

The 3D canvas supports intuitive multi-button mouse and touch gestures:

* **Rotate:** Left-click + Drag (or single-finger drag on touchscreens) rotates the camera around the current center of mass.
* **Translate (Pan):** Right-click + Drag (or two-finger drag) translates the camera in the screen-parallel plane.
* **Zoom:** Scroll wheel (or pinch-to-zoom) moves the camera along the view vector.
* **Center / Recenter:** Double-click on any atom or residue to re-center the camera rotation origin onto that coordinate.
* **Orthographic Asymmetric `1 : 3` Slab & GPU Black Depth-Fog:** Orthographic crystallographic projection with default **$4\,\text{Å}$** asymmetric slab (`-1.0 Å` front to `+3.0 Å` back) and calibrated linear GPU depth-fog into pure `#000000` black (`Shift + Scroll` or `<` / `>` adjusts slab width; `E` toggles fog).
* **Crystallographer Focus Mode (`Z`):** Expands the 3D viewport to ~94% of the screen with a minimal floating HUD (`Tri-Map`, `Sym [I]`, `HOH`, `Lbl [Q]`, `Wire [G]`, `Hist [U]`, `Exit [Z]`).
* **Residue-by-Residue Chain Walk (`Space` / `Shift+Space`):** Walks sequentially along polymer residues, locking the camera pivot on `CA` and recentering the $10.5\,\text{Å}$ electron density sphere live.
* **Unified Keyboard Shortcuts:** `T` (Tri-Map), `I` (Symmetry Mates), `U` (Density Histogram), `W` (Waters), `G` (Chicken-Wire / 3D Mesh), `Q` (3D Labels), `[` / `]` ($\mp 0.05\sigma$), `Home` / `End` (Stick Width), `Ctrl+G` (Go to Atom), `?` / `H` (Shortcuts Window).

---

## 4. Interactive Measurement Tools

### Distance Measurement
Clicking any two atoms activates the real-time distance ruler:
$$\Delta d = \sqrt{(x_2 - x_1)^2 + (y_2 - y_1)^2 + (z_2 - z_1)^2}$$
The distance is displayed in Angstroms ($\text{Å}$) with sub-picometer precision alongside the interacting atom labels (e.g., `A:ASP25:OD2 -- A:GLU102:OE2: 2.45 Å`).

### Bond Angle & Torsion Angle Analysis
* **Angle:** Select three consecutive atoms ($A - B - C$) to calculate the inter-bond angle $\theta \in [0^\circ, 180^\circ]$.
* **Dihedral (Torsion):** Select four consecutive atoms ($A - B - C - D$) to calculate the dihedral angle $\phi \in [-180^\circ, +180^\circ]$, useful for validating peptide backbone $\phi, \psi$ angles against the Ramachandran distribution.

---

## 5. Multi-Model Handling & Superposition

CarboxMol Workbench provides native support for multi-model coordinate files:
* **NMR Ensembles:** Step through conformational ensembles sequentially or display all models superimposed with opacity blending.
* **Crystallographic Alternate Conformations:** Inspect alternate location identifiers (`altloc` A, B, C) with occupancy-weighted rendering.
* **Structure Alignment:** Superimpose homologous structures or wild-type/mutant pairs using Kabsch minimum-RMSD rotational superposition directly within the browser session.
