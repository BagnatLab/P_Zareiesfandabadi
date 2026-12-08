# Fig1-curvature -plot.ipynb

## Purpose
Plots the signed 3D cell–cell interface curvature along the anterior–posterior (AP) axis for each timepoint of one longitudinally imaged larva (fish 5). Each timepoint is drawn as a sliding-window mean ± s.d.

## Figure panels
| Panel | Settings |
|---|---|
| **Fig. 1E**: 48–144 hpf | `DPFS_TO_OVERLAY = [2, 3, 4, 5, 6]`, `SAVE_NAME = "overlay_2dpf_6dpf_solid.png"` |
| **Fig. S1B**: 48–240 hpf | `DPFS_TO_OVERLAY = [2, ..., 10]`, `SAVE_NAME = "overlay_2dpf_10dpf_solid.png"` (as saved) |

`DPFS_TO_OVERLAY` is set twice in the settings block. The second line wins, so delete or comment it out to make 1E.

## Inputs
- `ROOT_DIR/<d>dpf/boundaries/averaged_data.csv` for each day, from `Boundary_curvature_and_cell_outer_shell.ipynb`. `ROOT_DIR = D:/passport/backedup/WT_10days/fish5/`.
- Columns used: `name`, `x_center_norm(um)`, `radius(um)`, `rmse`, `curvature(1/um)`, `error in curvature(1/um)`.

## Curvature sign convention
In `averaged_data.csv`, `curvature(1/um)` is always positive (1/|R|). The sign is stored in `radius(um)`: an interface is given a negative radius after its boundary PLY has been inspected. The notebook uses curvature = +curvature if radius > 0 and −curvature otherwise, so the plotted curvature is **signed**.

## Parameters
| Parameter | Value | Meaning |
|---|---|---|
| `RMSE_THRESHOLD` | None → automatic | Per-file cutoff = Q3 + 1 × IQR of `rmse`. Interfaces above it are removed |
| `RADIUS_THRESHOLD` | 1000 µm | Interfaces with \|R\| ≥ 1000 µm are set to curvature 0 (flat) |
| `FIXED_WINDOW_SIZE` | 15 interfaces | Sliding-window size |
| `USE_SEM` | False | Band = s.d. of the window (True would give s.e.m.) |
| `Y_SCALE` | 1e-2 | y-axis shown as ×10⁻² µm⁻¹ |

## Processing steps
1. For each day, load `averaged_data.csv`, apply the RMSE filter and the flat-interface rule, and assign the sign.
2. Sort interfaces by `x_center_norm(um)`. Slide a window of 15 consecutive interfaces along the axis, one step at a time.
3. For each window:
   - mean = trapezoid integral of curvature over x ÷ the window's x-span (an x-weighted mean)
   - position = midpoint of the window
   - band = s.d. of the 15 values
4. Overlay all days, each in its own colour, with a zero line.

## Outputs
- `ROOT_DIR/<SAVE_NAME>.png` and `.pdf`. These are the plotted figure; the notebook does not save a CSV of the window values.
- The values plotted are the rows of each day's `averaged_data.csv` after the filters above.

## Upstream / downstream
- **Upstream:** `Boundary_curvature_and_cell_outer_shell.ipynb`.
- **Downstream:** none.

## Dependencies
Python 3.12.12 (conda environment `o3d`); `numpy`, `pandas`, `matplotlib`.

## How to run
1. Set `ROOT_DIR`, `DPFS_TO_OVERLAY` and `SAVE_NAME`.
2. Run the cell.

The printed `Auto RMSE threshold` lines show the cutoff used for each day.
