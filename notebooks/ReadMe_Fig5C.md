# Fig5C.ipynb

## Purpose
Shows, for one representative ablation experiment, that both the volume gain of neighbouring cells and the curvature change of interfaces decay with distance from the ablation site. Both are plotted against distance from the puncture on one figure, with two y-axes:
- **left axis:** each non-ablated cell's net percent volume change over the recording
- **right axis:** each interface's curvature-change amplitude \|Δk\|

Each series has its own linear trend line.

## Figure panels
Cells are numbered from the top of the notebook, including the markdown cell.

| Cell | Panel | Output |
|---|---|---|
| Cell 4 | Data behind Fig. 5C | `Fig5C_net_volume_change_per_cell.csv`, `Fig5C_curvature_amplitude_per_interface.csv`, `Fig5C_trend_lines.csv` |
| Cell 5 | **Fig. 5C** | `Dataset_20__overlay__fullrec.pdf` and `.png` |

Cell 2 holds the paths and parameters. Cell 3 holds the functions.

## Inputs
- **Dataset:** `D:\ablation\9-19-24-col8-gfp-caax-3dpf\2024-09-19\New folder (4)`
  - 3 dpf, col8a1a:GFP-CAAX.
  - A copy is in `D:\data_code_for_paper\New folder (7)\New folder (25)`.
- **Timepoints:** eight folders, `New folder`, `New Folder (2)` … `New Folder (8)`. The first two are before ablation.
- **Times:** entered as minutes.seconds relative to ablation: −4.39, −2.39, 1.36, 3.36 … 11.36. So −4.39 means −4 min 39 s. A t = 0 point is inserted with the last pre-ablation value.
- **Volume:** `Results.csv` in each timepoint folder, the LimeSeg table.
  - **Columns used:** `Real Volume`, and `x_center_norm(um)`.
  - `x_center_norm(um)` is the position relative to the puncture. It is read from the first timepoint only.
  - Cells are matched across timepoints **by row order**. Each table has 30 rows.
- **Curvature:** `boundaries/averaged_data.csv` in each timepoint folder, from `Boundary_curvature_and_cell_outer_shell.ipynb`. Each file has 57 interfaces.
  - Interfaces are matched by `name`.
  - Only interfaces present at the first timepoint are kept.

## Parameters
| Parameter | Value | Meaning |
|---|---|---|
| `DIST_FILTER_UM` | 500 µm | Only cells and interfaces within 500 µm of the puncture are plotted |
| `MAX_RESPONSE_PCT` | 20 % | Cells with \|net ΔV\| > 20 % count as punctured and are dropped |
| `MAX_ANALYSIS_TIME_MIN` | None | Net ΔV is taken at the last timepoint (11.6 min) |
| `RADIUS_THRESHOLD` | 1000 µm | Interfaces with \|R\| ≥ 1000 µm are set to curvature 0 at every timepoint |
| `RMSE_THRESHOLD` | None | No sphere-fit RMSE filter |
| `NUM_INTERP_POINTS` | 100 | Each curvature trace is interpolated onto 100 points between t = 0 and the last timepoint |
| `SMOOTH_WINDOW_SIZE`, `SMOOTH_POLY_ORDER` | 15, 2 | Savitzky–Golay smoothing of each interpolated curvature trace |
| `HALF_WIDTH_UM` | 500 µm | Distance limit inside the curvature QC step |
| `JITTER_FRAC` | 0.004 | Small horizontal jitter (fixed seeds) so that overlapping points stay visible. This affects the plot only, not the CSVs or the trend lines |

## Method
1. **Net volume change.** For each cell, ΔV(t) = (V(t) − V₀) / V₀ × 100, where V₀ is the volume at the last pre-ablation timepoint. Net ΔV is the value at the last timepoint. It is plotted against \|x\|, the cell's distance from the puncture.
2. **Curvature-change amplitude.** For each interface:
   1. **Sign the curvature.** C is made negative when `radius(um)` < 0. This is the same convention used everywhere in the paper.
   2. **Interpolate and smooth.** Take t ≥ 0, interpolate onto 100 points, then apply Savitzky–Golay smoothing (window 15, order 2).
   3. **Baseline.** Subtract the value at t = 0, which equals the last pre-ablation value.
   4. **Amplitude.** \|Δk\| is the largest deviation from that baseline (maximum or minimum, whichever is farther).
3. **Curvature quality control.**
   - Fit Δk(t) = Δk∞ · (1 − e^(−λ·(t − t₀))) to each interface.
   - Keep only interfaces that pass all three thresholds below. Each threshold is set from this dataset:
     - R² ≥ max(0.4, 25th percentile of R²)
     - nRMSE ≤ min(0.35, 75th percentile of nRMSE)
     - amplitude ≥ max(0.001 µm⁻¹, 25th percentile of amplitude)
   - The QC thresholds and the number of interfaces that pass are printed in the log.
4. **Trend lines.** Ordinary least-squares line for each series (`numpy.polyfit`, degree 1).
5. **Axes.** The two y-axes are scaled so that their zero lines line up.

## Outputs
All outputs are written to `Fig5/Fig5C_outputs/`.
- **`Fig5C_net_volume_change_per_cell.csv`:** one row per cell. Columns:
  - `cell_row`: row in every `Results.csv`
  - `cell_name_first_tp`: LimeSeg name at the first timepoint
  - `x_center0_um`
  - `distance_um`
  - `net_dV_pct`
  - `included_in_Fig5C`
  - `excluded_reason`
- **`Fig5C_curvature_amplitude_per_interface.csv`:** one row per interface that passed QC and is plotted. Columns: `Boundary` (interface name `i_j`), `Position (um)`, `Distance (um)`, `Amplitude (1/um)`.
- **`Fig5C_trend_lines.csv`:** slope, intercept and n for each trend line.
- **`Dataset_20__overlay__fullrec.pdf` / `.png`:** Fig. 5C.

## Upstream / downstream
- **Upstream:** Fiji + LimeSeg, which produce `Results.csv`, and `Boundary_curvature_and_cell_outer_shell.ipynb`, which produces `boundaries/averaged_data.csv`.
- **Downstream:** none.

## Dependencies
Python 3.12.12 (conda environment `o3d`); `numpy`, `pandas`, `scipy`, `matplotlib`. The figure uses the Arial font.

## How to run
1. Check `DATASET["base_folder"]` in cell 2.
2. Run all cells.
