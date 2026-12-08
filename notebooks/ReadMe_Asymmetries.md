# Asymmetries.ipynb

## Purpose
Tests whether the pre-ablation curvature landscape predicts the anterior–posterior asymmetry of the response to ablation. For each ablation experiment the notebook computes:
- **Response asymmetry index (AI):** how much more the posterior interfaces respond than the anterior ones.
- **Curvature AI:** the same index for pre-ablation \|curvature\|.
- **Signed mean pre-ablation curvature** ⟨C⟩.

It then plots the response AI against ⟨C⟩ (**Fig. 5A**) and against the curvature AI (**Fig. 5B**), pooling 3D and 2D experiments, with the theory prediction overlaid.

## Figure panels
Cells are numbered from the top of the notebook, including empty cells.

| Cell | Panel / role | Output |
|---|---|---|
| Cell 3 | Defines `datasets`, the list of 3D experiments, and runs an earlier version of the 3D analysis. **Must be run first**, because cell 6 uses its `datasets` | Plots in the notebook only |
| Cell 6 | 3D analysis. Produces `asym_data_3D` and `resp_vs_meanC_csv`, **the 3D values used in the paper** | Plots in the notebook only |
| Cell 7 | 2D analysis from Excel sheets. Produces `asym_data_excel` and `resp_vs_meanC_excel` | Plots in the notebook only |
| Cell 11 | **Fig. 5A**: response AI vs signed pre-ablation ⟨C⟩, 3D + 2D, with the theory line and regression | `respSym_vs_meanC_with_theory.png/.pdf` in the current folder.
| Cell 13 | **Fig. 5B**: response AI vs pre-ablation curvature AI, 3D + 2D, with the theory line (average of three simulated cases) and regression | `D:\ablation\symmetry_scatter_annotated_with_theory_avg.png/.pdf` |
| Cells 8, 9, 12 | Earlier versions of these plots: no theory line, or 3D vs 2D comparison. Not in the paper | `respSym_vs_meanC.png` (cell 9), `D:\ablation\symmetry_scatter.png` (cell 12) |
| Cell 4 | Prints `asym_data_3D` | – |

## Inputs
### 3D experiments
Defined in cell 3; 20 experiments: Dataset 0–3, 5–16, 18, 20–22.
- **File read:** `<timepoint>/boundaries/averaged_data.csv` from `Boundary_curvature_and_cell_outer_shell.ipynb`. Columns used: `name`, `x_center_norm(um)`, `radius(um)`, `curvature(1/um)`.
- **Folders:** the same as in `length_and_time_scales.ipynb`; see `ReadMe_length_and_time_scales.md`.

### 2D experiments
Defined in cell 7; 7 Excel sheets of manually measured 2D interface curvature over time.

| Label | File |
|---|---|
| 4dpf-cellDiameters | `D:\ablation\4dpf\col8(gfpcaax)-cftr-h2a-tdtom\New folder (5)\2D Curvature Analysis.xlsx` |
| Synology Fish New Folder | `D:\ablation\4dpf\tg(cavin1b-mscarlet)-cavin1b(hsp701-yfp-lamin\New folder\Parsas Curvature Analysis -Synology Fish New Folder.xlsx` |
| New Folder Curvature Analysis (1) | `D:\ablation\4dpf\col8(gfpcaax)-cftr-h2a-tdtom\New folder\New Folder Curvature Analysis (1).xlsx` |
| 2025-04-22 intensities (NF) | `D:\ablation\4-22-2025-cavin1b-cfosmyl121-GFP-3dpf\2025-04-22\New folder\intensities1.xlsx` |
| 2025-04-22 intensities (NF3) | `D:\ablation\4-22-2025-cavin1b-cfosmyl121-GFP-3dpf\2025-04-22\New folder (3)\intensities.xlsx` |
| 2025-05-20 intensities | `D:\ablation\5-20-2025-4dpf-myosin\2025-05-20\New folder\intensities.xlsx` |
| 2025-05-19 intensities (NF4) | `D:\ablation\5-19-2025-3dpf-myosin\2025-05-19\New folder (4)\intensities.xlsx` |

**Archive copy:** the 2D data is archived in `D:\data_code_for_paper\New folder (9)`, one subfolder per experiment.
- Each subfolder holds the Excel sheet the notebook reads, plus the raw `.czi` time-lapse files it was measured from and, for most experiments, `times.txt`.
- **Matching:** each Excel sheet is byte-identical to the original. The `.czi` and `times.txt` files have the same names and sizes as the files in the original folder.
- **Running from the archive:** replace the path typed into cell 7 with the archive path. A few file names differ only in capitalisation (e.g. `intensities1.xlsx` → `Intensities1.xlsx`), which Windows ignores.

| Label | Original folder (`D:\ablation\…`) | Archive folder (`D:\data_code_for_paper\New folder (9)\…`) | Excel sheet in archive | Raw images in archive |
|---|---|---|---|---|
| 4dpf-cellDiameters | `4dpf\col8(gfpcaax)-cftr-h2a-tdtom\New folder (5)` | `New folder` | `2D Curvature Analysis.xlsx` | `New-30`, `New-31`, `New-67`–`New-71` `.czi` (no `times.txt`) |
| Synology Fish New Folder | `4dpf\tg(cavin1b-mscarlet)-cavin1b(hsp701-yfp-lamin\New folder` | `New folder (2)` | `Parsas Curvature Analysis -Synology Fish New Folder.xlsx` | `New-15`, `New-18`, `New-19` `.czi`; `times.txt` |
| New Folder Curvature Analysis (1) | `4dpf\col8(gfpcaax)-cftr-h2a-tdtom\New folder` | `New folder (3)` | `New Folder Curvature Analysis (1).xlsx` | `New-17`, `New-22`, `New-23` `.czi`; `times.txt` |
| 2025-04-22 intensities (NF) | `4-22-2025-cavin1b-cfosmyl121-GFP-3dpf\2025-04-22\New folder` | `New folder (4)` | `Intensities1.xlsx` | `New-43`–`New-47` `.czi`; `times.txt` |
| 2025-04-22 intensities (NF3) | `4-22-2025-cavin1b-cfosmyl121-GFP-3dpf\2025-04-22\New folder (3)` | `New folder (5)` | `intensities.xlsx` | `New-23`–`New-28` `.czi` (no `times.txt`) |
| 2025-05-20 intensities | `5-20-2025-4dpf-myosin\2025-05-20\New folder` | `New folder (6)` | `Intensities.xlsx` | `New-02`–`New-10` `.czi`; `Times.txt` |
| 2025-05-19 intensities (NF4) | `5-19-2025-3dpf-myosin\2025-05-19\New folder (4)` | `New folder (7)` | `Intensities.xlsx` | `New-52`–`New-54` `.czi`; `times.txt` |

### Theory
Typed into cells 11 and 13:
- **Cell 11:** 22 points, response AI vs mean curvature.
- **Cell 13:** three simulated cases at 12 curvature-AI values. Their average is plotted.

The simulation output is archived as `D:\data_code_for_paper\Assymetry_simulation.xlsx` (also `paper\Assymetry_simulation.xlsx`).

## Parameters
| Parameter | Value | Meaning |
|---|---|---|
| Radius threshold | 1000 µm | Interfaces with \|R\| ≥ 1000 µm are set to curvature 0 |
| `num_interp_points` | 100 | Each interface's curvature trace is interpolated onto 100 time points |
| `gentle_smooth` | Savitzky–Golay, window 5, order 2 | Light smoothing of each interpolated trace |
| `margin_factor` | 1.0 | Response threshold = 1 × s.d. of the pre-ablation curvature |
| `neighbor_window`, `negative_time_threshold` | 2, 1 | If an experiment has only one pre-ablation frame, the baseline s.d. is pooled from that interface and its 2 neighbours on each side |

## Method
For each experiment:
1. **Clean the data.**
   - Sign: curvature is signed from `radius(um)`.
   - Interfaces kept: those present at every timepoint with no missing curvature.
   - Each trace is interpolated and smoothed.
2. **Response of each interface.**
   1. **Subtract baselines.** Subtract the mean pre-ablation curvature, then the value at t = 0.
   2. **Threshold.** Take \|ΔC\| minus the threshold (1 × pre-ablation s.d.), set to 0 where below the threshold.
   3. **Integrate.** The response is the integral of that excess over the interpolated time range (AUC). It is set to 0 if the response never crosses the threshold after t = 0.
3. **Asymmetry index.**
   - Formula: AI = (mean_posterior − mean_anterior) / (mean_posterior + mean_anterior).
   - Posterior means x ≥ 0 and anterior means x < 0, relative to the puncture.
   - **Response AI** uses each interface's AUC.
   - **Curvature AI** uses each interface's \|C\| at the last pre-ablation time point.
4. **Signed mean pre-ablation curvature.** ⟨C⟩ is the mean signed C over all interfaces at the last pre-ablation time point.
5. **Regressions.** A least-squares line (black dashed) through all 3D + 2D points, plus Pearson's r.
   - Recomputing from the cell 6 and cell 7 lists gives:
     - **Fig. 5A:** n = 27, r = 0.738, p = 1.1 × 10⁻⁵
     - **Fig. 5B:** n = 27, r = −0.790, p = 9.5 × 10⁻⁷

## Outputs
- **Figures:** the files listed in the panel table above.
- **No CSV is saved.** The plotted values are in session variables:
  - `asym_data_3D` and `asym_data_excel`: (label, curvature AI, response AI)
  - `resp_vs_meanC_csv` and `resp_vs_meanC_excel`: (label, ⟨C⟩, response AI)
- Cell 6 and cell 7 also print each experiment's values in the log.

## Upstream / downstream
- **Upstream:**
  - `Boundary_curvature_and_cell_outer_shell.ipynb`, which produces `averaged_data.csv` for the 3D experiments.
  - The 2D curvature measurements in the Excel sheets listed above.
  - The theory simulation.
- **Downstream:** none.

## Dependencies
Python 3.12.12 (conda environment `o3d`); `numpy`, `pandas`, `scipy` (`savgol_filter`, `linregress`, `pearsonr`), `matplotlib`, `openpyxl`.

## How to run
1. Run cell 3, then cell 6 (3D), then cell 7 (2D).
2. Run cell 11 for Fig. 5A and cell 13 for Fig. 5B.
