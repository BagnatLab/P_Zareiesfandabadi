# Fig3.ipynb

## Purpose
Plots the time course of the response to two-photon ablation for each ablation experiment:
- interface curvature change
- percent cell volume change
- cell displacement
- displacement and curvature change overlaid on one plot

It also makes two 2D plots: the 2D curvature change and the 2D interface displacement. This one notebook makes the experimental time-course panels of **Fig. 3, Fig. 4, Fig. S2, Fig. S3 and Fig. S4**.

**Running cell 2 for each experiment.** Cell 2 holds one plotting script and a `datasets` list with one entry per ablation experiment. As saved, every entry except "Dataset 31" is commented out. To make a panel, uncomment that experiment's entry, comment out the others, and run the cell. Each run writes five figures for that experiment into `Fig4/plots/`.

## Figure panels
Cells are numbered from the top of the notebook.

### Cell 2: 3D experiments
Output files are `plots/<label>_<plot>.png` and `.pdf`.

| Dataset label | Experiment | `_curvature` | `_volume` | `_disp_com` | `_combined_disp_curv` |
|---|---|---|---|---|---|
| `Dataset_3` | 72 hpf, Fig. 3D | **Fig. 3F** | **Fig. 3G** | **Fig. S3B** | **Fig. S3C** |
| `Dataset 7` | 48 hpf, small mean curvature, Fig. 4A | **Fig. 4B** | **Fig. S4B** | – | **Fig. S4A** |
| `Dataset 1` | 72 hpf, large mean curvature, Fig. 4C | **Fig. 4D** | **Fig. S4E** | – | **Fig. S4D** |
| `Dataset 26` | 48 hpf, interface ablation with ECM not harmed (S2A) | – | **Fig. S2B** | – | – |
| `Dataset 26A` | 48 hpf, direct ECM ablation (S2C) | – | **Fig. S2D** | – | – |
| `Dataset 28` | 72 hpf, vacuolar membrane ablation (S2E) | – | **Fig. S2F** | – | – |
| `Dataset 31` | 72 hpf, interface ablation, cavin1b/Rab32a (S2G) | – | **Fig. S2H** | – | – |
| `Dataset 24` | 48 hpf, interface ablation, nfatc:Gal4; UAS:Rab32a (S2I) | – | **Fig. S2J** | – | – |

### Cells 3 and 5: 2D experiment
This is the 96 hpf single-plane time-lapse in Fig. 3B–C.

| Cell | Panel | Output |
|---|---|---|
| Cell 3 | **Fig. 3E**: 2D change in interface curvature over time | `D:\ablation\4dpf\col8(gfpcaax)-cftr-h2a-tdtom\New folder (5)\Curvature_excluding_mid_white.png/.pdf` |
| Cell 5 | **Fig. S3A**: 2D interface displacement vs position | `Fig4/kymograph_with_colormap_white.png/.pdf` |

## Inputs
### Cell 2
Each dataset entry has three fields:
- `base_folder`: one ablation experiment
- `time_points`: one sub-folder per timepoint
- `times`: acquisition time of each timepoint relative to ablation, in min

Each timepoint folder contains:
- **`Results.csv`** (LimeSeg table). Columns used: `Real Volume` (µm³) and `Center X-norm`, the AP position relative to the puncture (used only to color the traces).
- **`boundaries/averaged_data.csv`** from `Boundary_curvature_and_cell_outer_shell.ipynb`. Columns used: `name`, `radius(um)`, `curvature(1/um)`, `x_center_norm(um)`.
- **`boundaries/outer_surfaces/outer_surface_MASTER.csv`** from the same notebook. Column used: `COM_x`.

Matching across timepoints:
- Cells are matched **by row order** in `Results.csv` and in `outer_surface_MASTER.csv`.
- Interfaces are matched by `name` (`i_j`).

| Dataset | `base_folder` | Archive copy (`D:\data_code_for_paper\…`) |
|---|---|---|
| `Dataset_3` | `D:\ablation\9-19-24-col8-gfp-caax-3dpf\2024-09-19\New folder (6)` | `New folder (7)\New folder (5)` |
| `Dataset 7` | `D:\ablation\ABTZL-cftr-hsp-h2a-tdtom-col8a1a-gfpCaax-2dpf\fish2` | `New folder (7)\New folder (4)` |
| `Dataset 1` | `D:\ablation\ABTZL-cftr-hsp-h2a-tdtom-col8a1a-gfpCaax-3dpf\fish1` | `New folder (7)\New folder` |
| `Dataset 26` | `D:\ablation\Vac_ablation_two_photon\2022-11-11\cmn-tdt-col9a2gfpcaax-col8gfpcaax_2dpf\New folder (2)\ablation_inside-notochord-ECM-not-harmed` | `New folder (7)\New folder (14)\ablation_inside-notochord-ECM-not-harmed` |
| `Dataset 26A` | `…\New folder (2)\Ablation_of_ECM` (same parent as Dataset 26) | `New folder (7)\New folder (14)\Ablation_of_ECM` |
| `Dataset 28` | `D:\ablation\8-16-2025-3dpf\2025-08-16\New folder (3)` | `New folder (5)` |
| `Dataset 31` | `D:\ablation\8-16-2025-3dpf\2025-08-16\New folder (6)` | `New folder (8)` |
| `Dataset 24` | `D:\ablation\Vac_ablation_two_photon\2022-11-11\Tgki_(cavin1b-mscarlet_vps11;nfatc;gal4;;uas;rab32a_2dpf\fish1-1` | `New folder (7)\New folder (11)` |

### Cells 3 and 5
- **Cell 3:** `D:\ablation\4dpf\col8(gfpcaax)-cftr-h2a-tdtom\New folder (5)\2D Curvature Analysis1.xlsx`. Columns used:
  - `Time`, in min.sec
  - `Cell 0 (diameter)` … `Cell 8 (diameter)`, the diameter of the circle fitted to each interface in 2D
  - `position0(um)` … `position8(um)`
- **Cell 5:** `D:\ablation\4dpf\col8(gfpcaax)-cftr-h2a-tdtom\New folder (5)\kymograph.xlsx`. Columns used: `position` (µm from the puncture) and `edge width`, the interface displacement measured from the overlaid frames (µm).
- An archive copy of both Excel files is in `D:\data_code_for_paper\New folder (4)`.

## Parameters (cell 2)
| Parameter | Value | Meaning |
|---|---|---|
| `X_LIM` | ("data", 30) | x-axis runs from the first timepoint to 30 min. Change it per figure, e.g. to the last timepoint |
| `radius_threshold` | 1000 µm | Interfaces with R > 1000 µm are set to curvature 0 |
| `CURV_SCALE`, `CBAR_SCALE` | 1e-3, 1e2 | Axis scaling written into the labels: ΔC (×10⁻³ µm⁻¹) and position (×10² µm) |
| Colormap | magenta → grey → blue | Colour of each trace by position relative to the puncture: anterior is negative and magenta; posterior is positive and blue |

## Method (cell 2)
- **Synthetic t = 0 frame.** A t = 0 point is inserted with the value of the frame just before ablation, because no image can be taken during ablation. The grey band spans the last pre-ablation frame to the first post-ablation frame.
- **Curvature change (`_curvature`):**
  - **Sign.** Curvature is signed from `radius(um)`: negative R gives negative C.
  - **Baseline.** ΔC is each interface's curvature minus its curvature at the **first** timepoint.
  - **Mean lines.** Interfaces are split into posterior (x ≥ 0) and anterior (x < 0) by their position at the first timepoint. The thick lines show the mean ± s.d. of each group at each timepoint.
- **Volume change (`_volume`):**
  - ΔV(t) = (V(t) − V(first timepoint)) / V(first timepoint) × 100, one trace per cell.
  - Punctured cells are not removed.
- **Cell displacement (`_disp_com`):**
  - Displacement is COM_x(t) − COM_x(first timepoint).
  - The posterior and anterior means ± s.d. are shown as thick lines.
- **Overlay (`_combined_disp_curv`):**
  - Dashed lines show the posterior and anterior mean displacement (left axis).
  - Solid lines show the mean ΔC, scaled by a = max\|displacement\| / max\|ΔC\| so that both sets of curves fit on one plot.
  - The right axis is converted back to ΔC units.

## Method (cells 3 and 5)
- **Cell 3:**
  - Time is converted from min.sec to minutes.
  - Curvature is 2 / diameter, unsigned.
  - Each trace is shifted to start at 0.
  - The grey band is fixed at −51 s to +13 s: the last pre-ablation frame and the first post-ablation frame.
- **Cell 5:** a scatter of `edge width` against `position`.

## Outputs
- **Figures:** cell 2 writes `Fig4/plots/<label>_{curvature,volume,disp_com,disp_centerx,combined_disp_curv}.png/.pdf`. Cells 3 and 5 write the files listed in the panel tables above.
- **No CSV of plotted values is saved.** The plotted values come straight from the input `Results.csv`, `averaged_data.csv`, `outer_surface_MASTER.csv` and Excel files listed above.

## Upstream / downstream
- **Upstream:**
  - Fiji + LimeSeg, which produce `Results.csv`.
  - `Boundary_curvature_and_cell_outer_shell.ipynb`, which produces `averaged_data.csv` and `outer_surface_MASTER.csv`.
  - Manual 2D measurements in Fiji, which produce the two Excel files.
- **Downstream:** none.

## Dependencies
Python 3.12.12 (conda environment `o3d`); `numpy`, `pandas`, `matplotlib`, `openpyxl` (for the Excel files). The figures use the Arial font.

## How to run
1. **Cell 2:** uncomment the dataset you want in `datasets`, comment out the others, and set `X_LIM` if needed. Run the cell; figures go to `Fig4/plots/`.
2. **Cells 3 and 5:** run them as they are.

On Windows, start Jupyter from an activated `o3d` environment.
