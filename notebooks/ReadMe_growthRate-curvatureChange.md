# growthRate-curvatureChange.ipynb

## Purpose
Plots two things against AP position on one figure, with two y-axes, for each pair of timepoints:
- the change in interface curvature between the two timepoints (left axis)
- the relative growth rate of the cells, k = ln(V_later / V_earlier) / Δt (right axis)

## Figure panels
Cells are numbered from the top of the notebook, including empty cells.

| Cell | Panel | Data | Curvature used |
|---|---|---|---|
| Cell 2 (first code cell) | **Fig. 1H** (48→144 hpf pairs) and **Fig. S1E** (all pairs to 240 hpf) | Fish 5, consecutive days 2→3 … 9→10 dpf | **Signed** C, so y = ΔC |
| Cell 3 | **Fig. S1I** | Fish 3, 3 dpf → 5 dpf (same larva as Fig. 1B/1C) | **Absolute** \|C\|, so y = Δ\|C\| |
| Cell 4 | Not in the paper | Black-background presentation copy of cell 2 | Signed |

**Warning:** cell 4 saves to the same file names as cell 2 (`dualaxis_DELTAcurv_rate_<a>to<b>dpf.png`). Running it overwrites the paper figures with black-background versions.

## Inputs
- **Curvature (cells 2 and 4):** `ROOT_DIR/<d>dpf/boundaries/averaged_data.csv`, from `Boundary_curvature_and_cell_outer_shell.ipynb`. `ROOT_DIR = D:/passport/backedup/WT_10days/fish5/`.
- **Volume (cells 2 and 4):** `BASE_DIR/<d>dpf/all.xlsx`, the LimeSeg table. Columns: `Center X` (px), `Real Volume` (µm³).
- **Cell 3:** both files come from the explicit folders in `PAIR`: `D:\F0-tg-cavin1b-cfos-myl12.1-gfp-tgki-cavin1b-mscarlet\{3dpf,5dpf}\fish3\New folder (2)`. It reads `boundaries/averaged_data.csv`, plus `all.xlsx`, or `Results.csv` if that is missing.

## Curvature sign convention
`curvature(1/um)` in `averaged_data.csv` is always positive. The sign is stored in `radius(um)`, which is negative for interfaces curved the other way.
- Cells 2 and 4 apply that sign.
- Cell 3 reassigns the unsigned value straight afterwards (line `df["curvature(1/um)"] = curv`), so it uses \|C\|.

## Matching between timepoints
- **Interfaces** are matched by `name` (`i_j`).
- **Cells** are matched by row number in `all.xlsx` (row k = cell k).

Both assume the cells are numbered the same way on both days.

## Parameters
| Parameter | Value | Meaning |
|---|---|---|
| `pixel_to_micron` | 0.7279847 µm/px | Converts `Center X` to µm |
| `RMSE_THRESHOLD` | None → automatic | Q3 + 1 × IQR of `rmse` per file. Interfaces above it are removed |
| `RADIUS_THRESHOLD` | 1000 µm | Meant to set flat interfaces to 0. In cells 2 and 3 this is undone a few lines later, so it has no effect. Curvatures this large are ≤ 0.001 µm⁻¹ anyway |
| `FIXED_WINDOW_SIZE_CURV` | 15 interfaces | Sliding window for the ΔC mean ± s.d. |
| `RATE_TYPE` | relative | k = ln(V_b / V_a) / Δt (day⁻¹) |
| `FIXED_WINDOW_SIZE_RATE` | 10 cells | Sliding window for the growth-rate mean ± s.d. |
| `MIN_VALID_IN_WINDOW` | 8 | Fewest finite values a growth-rate window needs |
| `USE_SEM` | False | Bands are s.d. |
| `Y_SCALE_CURV`, `Y_SCALE_RATE` | 1e-2, 1e-1 | Axis scaling shown in the labels (cell 2) |

## Processing steps
1. **Curvature change:** merge the two days by interface name. ΔC = C(later) − C(earlier). Error bars = √(σ_earlier² + σ_later²), from `error in curvature(1/um)`. x = the later day's x-centre, shifted so the first interface is at 0.
2. **Growth rate:** match cells by row. k = ln(V_later / V_earlier) / Δt. x = the later day's `Center X` × pixel size, shifted so the first cell is at 0.
3. **Smoothing:** each series is smoothed with a sliding window: x-weighted (trapezoid) mean, ± s.d. band. Individual points are drawn faintly.
4. **Axes:** the two y-axes are scaled so their zero lines line up.

## Outputs
- **Cell 2:** `dualaxis_DELTAcurv_rate_<a>to<b>dpf.png` and `.pdf`, one per day pair, written to the notebook's folder (`fig1/`).
- **Cell 3:** `dualaxis_DELTAcurv_rate_3to5dpf_explicitpair.png` and `.pdf`, written to `D:\F0-tg-cavin1b-cfos-myl12.1-gfp-tgki-cavin1b-mscarlet\_combined_fish3_3dpf_5dpf\`.
- **Cell 4:** `dualaxis_DELTAcurv_rate_<a>to<b>dpf.png` in `fig1/`. These overwrite cell 2's files.
- No CSV of plotted values is saved. The plotted values come straight from the input `averaged_data.csv` and `all.xlsx` files.

## Upstream / downstream
- **Upstream:** `Boundary_curvature_and_cell_outer_shell.ipynb` and LimeSeg.
- **Downstream:** none.

## Dependencies
Python 3.12.12 (conda environment `o3d`); `numpy`, `pandas`, `matplotlib`, `openpyxl`.

## How to run
- **Fig. 1H / S1E:** run cell 2.
- **Fig. S1I:** run cell 3.
- Do not run cell 4 after cell 2 unless you want the black-background versions.
