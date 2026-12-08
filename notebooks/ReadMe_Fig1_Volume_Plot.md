# Fig1-Volume-Plot.ipynb

## Purpose
Plots the volume of vacuolated notochord cells along the anterior–posterior (AP) axis. It pools the longitudinally imaged larvae: each larva is binned by cell index, then the bins are averaged across larvae with every larva weighted equally.

## Figure panels
Cells are numbered from the top of the notebook, including empty cells.

| Cell | Panel | Settings |
|---|---|---|
| Cell 2 (first code cell) | **Fig. 1D**: mean cell volume along AP, 48–144 hpf, n = 7 larvae | `DAYS = [2, 3, 4, 5, 6]` (as saved) |
| Cell 2 (first code cell) | **Fig. S1A**: same, 48–240 hpf | `DAYS = [2, 3, ..., 10]` (uncomment the second `DAYS` line) |
| Cell 3 | Not in the paper | Fish 3, 3 dpf vs 5 dpf, single-cell volumes with bin mean ± within-bin SD |

## Inputs
- **Folders:** `FISH_DIRS` lists seven larvae: `D:/passport/backedup/WT_10days/fish1` … `fish7`.
- **Per-day file:** `<fish>/<d>dpf/all.xlsx` (or `Results.csv` if `all.xlsx` is missing). This is the LimeSeg results table, one row per cell.
- **Columns used:**
  - `Center X`: AP position in pixels
  - `Real Volume`: cell volume in µm³

## Parameters
| Parameter | Value | Meaning |
|---|---|---|
| `PIXEL_TO_MICRON` | 0.7279847 µm/px | Converts `Center X` to µm |
| `NORMALIZE_X_TO_FIRST` | True | AP position 0 = most anterior cell of each larva and day |
| `BIN_SIZE` | 10 cells | Cells per bin, binned by sorted cell index |
| `MIN_CELLS_PER_BIN` | 5 | Bins with fewer cells are dropped (the last, partial bin) |
| `MIN_FISH_PER_BIN` | 1 | Minimum number of larvae for a bin to be plotted |
| `MIN_FISH_FOR_SEM` | 2 | Minimum number of larvae for an s.e.m. band |
| `Y_SCALE` | 1e4 | y-axis shown as ×10⁴ µm³ |

## Processing steps
1. For each larva and day, sort cells by AP position. Convert to µm and set the first cell to 0.
2. Group the sorted cells into bins of 10. For each bin, compute the mean AP position and mean volume (the per-larva bin average, plotted as dots).
3. For each bin index, average across larvae with each larva weighted equally. The mean is the line; ± s.e.m. across larvae is the shaded band.

## Outputs
- `<fish7>/_combined/abs_volume_vs_APpos_2-10dpf.png` / `.pdf`: the figure.
  - **Note:** the name says "2-10dpf" whatever `DAYS` is set to. Running for 1D and then for S1A overwrites the same file.
- `bin_summary_per_fish_INDEXBIN_equalfish.csv`: per-larva bin values, i.e. the dots. Columns: `dpf`, `fish_dir`, `bin_idx`, `bin_cell_start`, `bin_cell_end`, `n_cells_in_bin`, `x_mean`, `vol_mean`.
- `bin_summary_across_fish_INDEXBIN_equalfish.csv`: across-larva values, i.e. the line and band. Columns: `dpf`, `bin_idx`, `n_fish`, `n_cells_total`, `x_mean`, `x_sd`, `x_sem`, `vol_mean`, `vol_sd`, `vol_sem`.
- Both CSVs are written to the folder Jupyter is running in (`fig1/`), not to `_combined/`.
- Cell 3 writes the figure and `raw_single_cells_3dpf_5dpf.csv` / `binned_mean_sd_3dpf_5dpf.csv` to `D:\F0-tg-cavin1b-cfos-myl12.1-gfp-tgki-cavin1b-mscarlet\_combined_fish3_3dpf_5dpf\`.

## Upstream / downstream
- **Upstream:** Fiji + LimeSeg segmentation (gives `all.xlsx` / `Results.csv`).
- **Downstream:** none. This notebook does not use `Boundary_curvature_and_cell_outer_shell.ipynb`.

## Dependencies
Python 3.12.12 (conda environment `o3d`); `numpy`, `pandas`, `matplotlib`, `openpyxl` (used to read `.xlsx`).

## How to run
1. Set `FISH_DIRS` and `DAYS`.
2. Run the first code cell.
3. Copy the PNG/PDF somewhere safe before re-running with the other `DAYS` setting.
