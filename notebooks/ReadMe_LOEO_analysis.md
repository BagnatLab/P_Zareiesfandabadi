# LOEO_analysis.ipynb

## Purpose
Tests whether the curvature change at a cell–cell interface can be predicted from the difference in growth rate between the two cells on either side. The test is leave-one-edge-out (LOEO): each interface (edge) is held out in turn and predicted from the other edges that touch the same cell.

## Figure panels
Cells are numbered from the top of the notebook, including empty cells.

| Cell | Panel | Output file |
|---|---|---|
| Cell 1 | **Fig. S1F**: LOEO fit for cell 45, held-out edge 45–47, 48→72 hpf | `cell_45_fit.png/.pdf` |
| Cell 1 | **Fig. S1F inset**: cell-45 neighbourhood diagram | `cell_45_network.png/.pdf` |
| Cell 1 | Not in the paper (QC) | `LOEO_correctness_2to3dpf.png/.pdf` |
| Cell 2 | **Fig. S1G**: sign accuracy for each pair of consecutive days | `daypair_sign_accuracy_clusterCI.png/.pdf` |
| Cell 2 | **Fig. S1H**: magnitude skill for each pair of consecutive days | `daypair_magnitude_skill_clusterCI.png/.pdf` |

## Inputs
- `BASE_DIR = D:/passport/backedup/WT_10days/fish5`
- **Volume:** `BASE_DIR/<d>dpf/all.xlsx`, the LimeSeg table, column `Real Volume`. Row k is cell k, and must match the cell numbers in the interface names.
- **Curvature:** `BASE_DIR/<d>dpf/boundaries/averaged_data.csv`, from `Boundary_curvature_and_cell_outer_shell.ipynb`.
- **Days:**
  - Cell 1 uses `DAY0, DAY1 = 2, 3`.
  - Cell 2 finds every `<d>dpf` folder by itself (`DAYS = None`) and runs every consecutive pair, 2→3 … 9→10.

## Curvature sign convention
`curvature(1/um)` is always positive. The sign comes from `radius(um)`: negative radius gives negative curvature. If an interface appears more than once in a file, its curvatures are averaged.

## Parameters
| Parameter | Value | Meaning |
|---|---|---|
| `MIN_TRAIN_EDGES` | 2 | Fewest training edges needed to fit a slope and intercept |
| `RIDGE_LAMB` | 1e-6 | Small ridge (L2) penalty on the slope, for numerical stability |
| `EPS_DC` | 0.0 | Keep all edges, including those with ΔC = 0 |
| `USE_UTILITY_FILTER` | False | No quality-flag filtering |
| `BOOT_N` | 2000 | Number of cluster-bootstrap resamples |
| `RNG_SEED` | 0 | Random seed. Cell 2 offsets it per day pair (+1000·d0 sign, +1500·d0 gain, +2000·d0 magnitude) |

## Method
1. **Edge table:** for each interface (i, j) present on both days:
   - growth rates k = ln(V₁/V₀) / Δt for cells i and j
   - Δk = k_j − k_i
   - ΔC = C(day 1) − C(day 0)
2. **LOEO:** for each edge (i, j), take the other edges that touch cell i and those that touch cell j, and use whichever set is larger (it needs at least 2). Fit ΔC = a·Δk + b on that set, with the ridge penalty. Predict ΔC for the held-out edge.
3. **Sign accuracy:** the fraction of edges where sign(predicted ΔC) = sign(measured ΔC). Edges where either sign is zero are left out.
   - Baseline rule: sign(ΔC) = −sign(Δk).
   - The LOEO model and the baseline are compared with McNemar's test (exact binomial when SciPy is available).
4. **Magnitude skill:** 1 − MAE_model / MAE_zero. MAE is mean absolute error; MAE_zero is the error of always predicting ΔC = 0.
5. **Confidence intervals:** 95% cluster bootstrap. The cells used for fitting are resampled with replacement.

## Outputs
All outputs are written to the notebook's folder (`fig1/`).
- **Cell 1:** the three figures listed in the table above. The accuracy, McNemar and bootstrap results are printed, not saved.
- **`daypair_loeo_summary_FULL.csv`:** one row per day pair; these are the values plotted in S1G and S1H. Columns:
  - `day0`, `day1`, `pair_label`
  - `n_edges_total`, `n_edges_nonzero_sign`
  - `sign_acc`, `sign_ci_lo/md/hi`, `baseline_sign_acc`, `sign_gain`, `sign_gain_ci_lo/md/hi`
  - `mcnemar_b01`, `mcnemar_b10`, `mcnemar_chi2`, `mcnemar_p`
  - `mae_model`, `mae_zero`, `mag_skill`, `mag_ci_lo/md/hi`
- **`daypair_eval_all.csv`:** every evaluated edge for every day pair, with true and predicted values and signs, and the cell used for fitting.
- **Figures:** `daypair_sign_accuracy_clusterCI.png/.pdf` and `daypair_magnitude_skill_clusterCI.png/.pdf`.
  - The "N" printed on each sign-accuracy bar counts edges with a nonzero sign.
  - The "N" on each magnitude bar counts all evaluated edges.

## Upstream / downstream
- **Upstream:** `Boundary_curvature_and_cell_outer_shell.ipynb` and LimeSeg.
- **Downstream:** none.

## Dependencies
Python 3.12.12; `numpy`, `pandas`, `matplotlib`, `openpyxl`, `scipy` (optional, for the exact McNemar test).

## How to run
1. Set `BASE_DIR`.
2. Run cell 1 for S1F and its inset. Change `cell_idx` and `holdout_pair` to show a different example.
3. Run cell 2 for S1G, S1H and the CSVs.
