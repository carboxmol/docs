# Electron Density Map Viewing & Real-Space Carving

**CCP4/MRC Binary Map Interpretation, $\sigma$-Contour Leveling & Active Site Carving**

---

## 1. Crystallographic Electron Density Maps

In macromolecular X-ray crystallography, atomic models are validated and refined against experimental electron density distributions $\rho(\mathbf{r})$ synthesized via Fourier transformation of observed structure factor amplitudes $|F_o|$ and model-calculated phases $\alpha_c$:

$$\rho(\mathbf{r}) = \frac{1}{V} \sum_{\mathbf{h}} |F(\mathbf{h})| \exp[-2\pi i \mathbf{h} \cdot \mathbf{r} + i \alpha(\mathbf{h})]$$

### Standard Map Types Supported
* **$2mF_o - DF_c$ Map (Maximum Likelihood Weighted):** Represents the primary reconstructed electron density, where $m$ is the figure of merit and $D$ is the Luzzati coordinate error factor. Standard visualization level is $1.0\sigma - 1.5\sigma$.
* **$mF_o - DF_c$ Difference Map:** Identifies discrepancies between the experimental diffraction data and the atomic model. Positive density ($+3.0\sigma$, green mesh) indicates unmodeled atoms, bound water molecules, or ions. Negative density ($-3.0\sigma$, red mesh) indicates model errors, erroneous atom placement, or partial occupancy.

---

## 2. Binary Map File Formats

CarboxMol natively decodes and visualizes industry-standard binary density formats:

| Format | Specification | Features |
| :--- | :--- | :--- |
| **BinaryCIF (VolumeServer)** | Gzip-compressed MessagePack / BinaryCIF (`maps.rcsb.org`, PDBe DensityServer) | Delivers both $2mF_o - DF_c$ and $mF_o - DF_c$ maps in ~300 KB–1.5 MB for instant streaming in Safari/WebKit, Chrome, Firefox, and iOS/Android PWAs. |
| **CCP4** | Standard crystallographic map format (Mode 2: 32-bit floating point) | Header contains unit cell dimensions ($a, b, c, \alpha, \beta, \gamma$), grid size ($N_x, N_y, N_z$), space group number, and mean/RMS statistics. |
| **MRC / MRC2014** | Universal electron microscopy format | Fully compatible with single-particle cryo-EM reconstructions and tomograms. |

---

## 3. Real-Space Density Carving

Rendering entire macromolecular unit cells creates excessive GPU overhead and visual clutter. CarboxMol features a dynamic **Real-Space Map Carver** that extracts localized density spheres:

### Focal Sphere & Real-Space Density Scope
Given a focal center $\mathbf{r}_0$ and focal radius $R_{\text{focus}}$ (default **$10.5\,\text{Å}$**, covering a full $21\,\text{Å}$ close-up diameter):
$$\mathcal{V}_{\text{focus}} = \{ \mathbf{r} \in \mathcal{V} \mid \|\mathbf{r} - \mathbf{r}_0\| \le R_{\text{focus}} \}$$

In focal modes (**Focus `10.5 Å`**, **Pocket `4.5 Å`**, **Residue `2.0 Å`**), CarboxMol renders complete unbroken density around protein atoms, solvent waters, and unmodeled positive/negative difference peaks without cutting off valid peaks. In **All Atoms** mode, voxel-space atom carving suppresses distant bulk-solvent Fourier noise across the unit cell.

---

## 4. Orthogonal Chicken-Wire Engine & Interactive Sigma Histogram

Within CarboxMol Studio (`v0.8.2`), experimental density maps render by default via an authentic Coot / GemmiMol-style **Orthogonal Chicken-Wire Engine** directly into GPU `GL_LINES`:

```text
BinaryCIF / CCP4 Mode-2 Voxel Grid (Nx x Ny x Nz)
  └── 2x Separable 3D Catmull-Rom Tricubic Sub-Grid (~0.42 Å -> ~0.21 Å)
        └── 2D Marching Squares Slices along XY, YZ, and XZ Grid Planes
              └── Pure GPU GL_LINES + Perspective WebGL Depth-Fog (#000000)
```

Users can also switch instantaneously (`G` shortcut) between **Chicken-Wire** and **3D Mesh** (Marching Cubes wireframe).

### Studio Density Controls & Validation
* **Default Contours:** Sapphire-cobalt `#4b7df5` for $2mF_o - DF_c$ at **$1.5\sigma$**, emerald `#2bd965` for $+mF_o - DF_c$ at **$+3.0\sigma$**, and crimson `#f0445c` for $-mF_o - DF_c$ at **$-3.0\sigma$**.
* **Live Sigma Histogram (`U`):** Interactive $\sigma$-distribution histogram supporting direct click/drag threshold scrubbing alongside `[` / `]` ($\mp 0.05\sigma$) and `Alt + Wheel`.
* **Multi-Atom Superposition RSCC:** Client-side real-space correlation coefficient (CC) computed against an isotropic heavy-atom Gaussian superposition envelope consistent with the peak $\sigma$ validation badge.
