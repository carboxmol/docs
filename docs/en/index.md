# CarboxMol Documentation

**Universal 3D Macromolecular Crystallography Workbench, Interactive WebGL Studio & GROMACS MD Simulation Suite**

**Authors:** Suleiman M. Hajizadeh & Prof. Garib N. Murshudov  
*Version:* 0.8.3  
*Platform:* CarboxMol Structural Biology Platform  
*Corresponding Author:* `suleyman.hacizade1@gmail.com`  
*Official Web Studio:* [https://carboxmol.github.io/studio.html](https://carboxmol.github.io/studio.html)  
*Documentation Portal:* [https://carboxmol.readthedocs.io/en/latest/](https://carboxmol.readthedocs.io/en/latest/)

---

## 1. Overview

**CarboxMol** is an open-source, universal 3D macromolecular crystallography workbench, real-space refinement engine, interactive WebGL visualization studio, and molecular dynamics simulation suite. It is engineered for crystallographers, biophysicists, and structural biologists who require rigorous atomic coordinate analysis, interactive electron density map carving, bioinorganic coordination geometry classification, and automated molecular dynamics workflows.

### Core Capabilities
* **Interactive 3D WebGL Studio & PWA:** High-performance hardware-accelerated molecular rendering supporting secondary structure cartoons, ribbons, sticks, CPK van der Waals spheres, transparent solvent-accessible surfaces, and clipping planes.
* **Electron Density Map Viewing & Carving:** Native binary BinaryCIF/CCP4/MRC map reading, dynamic $\sigma$-contour level slicing, and real-space local map carving ($2mF_o - DF_c$ and $mF_o - DF_c$) around selected residues, ligands, and catalytic sites.
* **Bioinorganic Metal Coordination Engine:** Automated detection and classification of transition and divalent metal coordination polyhedra ($\text{Zn}^{2+}, \text{Mg}^{2+}, \text{Ca}^{2+}, \text{Fe}^{2+}/\text{Fe}^{3+}, \text{Mn}^{2+}, \text{Cu}^{2+}$) into 4-fold (tetrahedral, square planar) and 6-fold (octahedral) geometries.
* **Non-Covalent Interaction Analysis (PLI):** Quantitative detection of salt bridges, $\pi\text{--}\pi$ stacking, cation--$\pi$ interactions, and hydrogen bonding networks.
* **Real-Space Geometric Refinement:** Torsion-angle and bond-distance regularization with iterative convergence reporting.
* **GROMACS Molecular Dynamics Suite:** End-to-end automated pipelines for structure topology generation, solvation, ionization, energy minimization (steepest descent / conjugate gradient), NVT/NPT equilibrations, and production MD trajectories.
* **CarboxMol Crystallographic Language (CXL):** Scriptable macro execution language for automated, reproducible batch modeling and structure manipulation.
* **Headless Terminal CLI & Microservices Server:** Direct command-line utility (`carboxmol`) and local server daemon for structural workflows.

---

## 2. Architecture & Data Model

CarboxMol is built on a hierarchical, memory-efficient atomic data model:

```text
Structure (PDB/mmCIF Entry, Space Group, Unit Cell)
  └── Model (NMR Ensemble or Crystallographic Alternate States)
        └── Chain (Polypeptide, Nucleic Acid, Solvent, Heterogen)
              └── Residue (Standard Amino Acid, Nucleotide, Ligand)
                    └── Atom (Coordinates [x, y, z], B-Factor, Occupancy, Element)
```

### Module Organization
* `carboxmol.core.structure`: Core object hierarchy with spatial KD-tree indexing for neighbor searches.
* `carboxmol.refinement`: Real-space geometric refinement and stereochemical regularization engine.
* `carboxmol.modeling.metal`: Polyhedral geometry classifier for metalloprotein active sites.
* `carboxmol.interactions`: Non-covalent protein-ligand and residue-residue contact network analyzer.
* `carboxmol.macro`: Interpreter and runtime parser for `.cxl` macro scripts.
* `carboxmol.density`: Binary CCP4/MRC parser, isocontour surface generator, and map carver.
* `carboxmol.gromacs`: GROMACS pipeline orchestrator and parameter generator.

---

## 3. Web Studio & PWA Access (No Standalone Desktop Installer Required)

**CarboxMol** is delivered exclusively as a **Web-native 3D Crystallographic Studio & Installable Progressive Web App (PWA)** — no standalone desktop application installer or OS binary is required:

* **Launch directly in any modern browser:** [https://carboxmol.github.io/studio.html](https://carboxmol.github.io/studio.html)
* **Install as a Cross-OS PWA:**
  * **Chrome / Edge / Brave (macOS, Windows, Linux):** Open the Studio URL and click **Install CarboxMol** in the address bar.
  * **Safari on macOS:** Open the Studio URL and choose **File -> Add to Dock...**.
  * **iOS / iPadOS (Safari):** Tap **Share -> Add to Home Screen**.
  * **Android (Chrome / Edge):** Tap menu -> **Install app**.

### Optional Local Developer / Compute Bridge (Pre-Release Source)
For institutional developers running an optional local compute bridge (e.g., local GROMACS execution), the pre-release source modules (`carboxmol.core`, `carboxmol.macro`, `carboxmol.gromacs`) are installed from source once repository access is granted (not yet published on public PyPI):

```bash
git clone https://github.com/carboxmol/carboxmol.git
cd carboxmol
pip install -e .
python -c "import carboxmol; print('CarboxMol version:', carboxmol.__version__)"
```

---

## 4. Quickstart: Inspecting a Structure in CarboxMol Web Studio

Open any PDB entry directly in the browser via URL parameter or the Studio search bar:

* `https://carboxmol.github.io/studio.html?pdb=3X2M` — Human Aldose Reductase (0.93 Å, Asp149–Glu162 LBHB)
* `https://carboxmol.github.io/studio.html?pdb=1OEW` — Endothiapepsin (0.90 Å sub-atomic benchmark)

Inside the Studio's built-in **Carbox · CXL Terminal**, you can execute interactive Carbox commands and `.cxl` macros directly in the browser without installing any desktop software:

```text
carbox analyze 3X2M
carbox density 3X2M
carbox ligands 3X2M
```

---

## 5. Web Studio & Graphical Resources

* **Interactive WebGL Studio (PWA):** [https://carboxmol.github.io/studio.html](https://carboxmol.github.io/studio.html)
* **Official Web Portal:** [https://carboxmol.github.io/](https://carboxmol.github.io/)
* **PWA & Access Hub:** [https://carboxmol.github.io/downloads.html](https://carboxmol.github.io/downloads.html)
