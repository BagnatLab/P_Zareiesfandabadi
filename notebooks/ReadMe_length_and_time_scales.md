# length_and_time_scales.ipynb

## Purpose
Estimates how far, and how fast, the curvature response to ablation spreads along the notochord. Data are pooled across ablation experiments.
- **Length scale:** how the curvature-change amplitude \|Δk\| decays with distance from the puncture. Fitted as A(r) = A₀·e^(−r/L).
- **Timescale:** how the response time τ of each interface increases with distance. Fitted as τ(r) = a + b·r, which gives an effective speed v = 1/b.
- **Fig. 5D:** the length scale on each side of each experiment, plotted against that side's pre-ablation absolute curvature, with the theory prediction overlaid.

The pooled binned table is used in the Methods (propagation timescale, ≈ 44 µm/min; spatial decay length, L ≈ 675 µm) and is reported as Table 1.

## Figure panels
Cells are numbered from the top of the notebook.

| Cell | Panel / role | Output |
|---|---|---|
| Cell 1 | Per-experiment curvature analysis, pooled binned profiles and side-specific length scales. Asks three `input()` questions (see "How to run") | Plots for each dataset (shown in the notebook only). Saved: `global_tau_vs_distance_TIME-pooled.png`, `global_amp_vs_distance_LENGTH-pooled.png`, `lengthscale_vs_precurv_side.png` (current folder). Printed: per-dataset summary, the GLOBAL binned tables (**Table 1**), the global L and τ-scaling fits |
| Cell 2 | Notes: the dataset selections used for the paper, and a copy of the TIME-pooled table | – |
| Cell 3 | **Fig. 5D**: decay length scale vs pre-ablation absolute curvature, with the theory line | `C:\Users\parsa\OneDrive - Duke University\paper\lengthscale_vs_curvature_square_transparent.png/.pdf` |

## Inputs
`datasets` in cell 1 lists 21 ablation experiments ("Dataset 0" … "Dataset 22"; 4 and 19 are not used).
- **Fields per entry:** `base_folder`, `time_points` (one sub-folder per timepoint) and `times` (min.sec relative to ablation, converted to minutes with `mmss_to_minutes`).
- **File read:** `<timepoint>/boundaries/averaged_data.csv` from `Boundary_curvature_and_cell_outer_shell.ipynb`. Columns used: `name`, `x_center_norm(um)` (position relative to the puncture), `radius(um)`, `curvature(1/um)`.
- **Matching:** interfaces are matched by `name`. Only interfaces present at the first timepoint are kept.

| Dataset | `base_folder` (under `D:\ablation\`) |
|---|---|
| 0 | `3dpf-gfpcaax-h2a-tdtom\New folder (2)` |
| 1, 2 | `ABTZL-cftr-hsp-h2a-tdtom-col8a1a-gfpCaax-3dpf\fish1`, `\fish2` |
| 3, 5, 6, 20 | `9-19-24-col8-gfp-caax-3dpf\2024-09-19\New folder (6)`, `(5)`, `(2)`, `(4)` |
| 8 | `9-19-24-col8-gfp-caax-3dpf\2024-09-19\New folder\left` |
| 7, 9 | `ABTZL-cftr-hsp-h2a-tdtom-col8a1a-gfpCaax-2dpf\fish2`, `\fish1` |
| 10, 11, 22 | `TGKI-cmn-tdtom-col8-gfpcaax-4dpf\2024-12-01\New folder (2)`, `New folder`, `New folder (3)` |
| 12, 14, 15 | `5-20-2025-4dpf-myosin\2025-05-20\New folder (2)`, `(3)`, `(4)` |
| 13 | `4-22-2025-cavin1b-cfosmyl121-GFP-3dpf\2025-04-22\New folder (2)` |
| 16 | `4dpf\col8(gfpcaax)-cftr-h2a-tdtom\New folder (4)` |
| 17 | `9-10-2024-col8-gfp-caax-3dpf\2024-09-10\New folder (3)` |
| 18 | `9-18-24-col8-gfp-caax-2dpf\2024-09-18\New folder\New folder (2)` |
| 21 | `col8a1a-gfpcaax-3dpf\fish3` |

**Theory curve (cell 3):** five (curvature, length scale) points from the simulation are typed into the cell (`theory_x`, `theory_y`). The simulation output is archived as `D:\data_code_for_paper\Decay_length.xlsx` (also `paper\Decay_length.xlsx`).

## Parameters
| Parameter | Value | Meaning |
|---|---|---|
| Radius threshold | 1000 µm | Interfaces with \|R\| ≥ 1000 µm are set to curvature 0 |
| Interpolation / smoothing | 100 points, Savitzky–Golay window 15, order 2 | Each interface's curvature trace for t ≥ 0 (same functions as `Fig5C.ipynb`) |
| QC thresholds (each dataset) | R² ≥ max(0.4, Q1), nRMSE ≤ min(0.35, Q3), amplitude ≥ max(0.001 µm⁻¹, Q1) | An interface is kept only if its exponential fit passes all three |
| `half_width_um` | 500 µm | Only interfaces within 500 µm of the puncture are used |
| Bin width | 100 µm (global tables), **50 µm** (side-specific length scale, Fig. 5D) | Distance bins for the median amplitude and median τ |

## Method
1. **Per interface.**
   1. **Sign and baseline.** Curvature is signed from `radius(um)`. A synthetic t = 0 frame is inserted with the last pre-ablation value. Each trace is taken relative to its t = 0 value.
   2. **Interpolate and smooth.** The t ≥ 0 trace is interpolated onto 100 points and smoothed with Savitzky–Golay.
   3. **Amplitude.** \|Δk\| is the largest deviation from baseline.
   4. **Exponential fit.** Δk(t) = Δk∞·(1 − e^(−λ(t − t₀))) is fitted.
   5. **Response time.** τ = t₀ + ln 2 / λ, the time at which the fitted response reaches half of its final value.
2. **QC.** Interfaces whose fits fail the dataset's thresholds, or that lie more than 500 µm from the puncture, are dropped.
3. **Pooled profiles.**
   1. **Pool.** Chosen datasets are pooled, and amplitude and τ are binned by distance r = \|x\| (100 µm bins, median per bin).
   2. **Length scale.** ln(A_median) = m·r + c is fitted, giving L = −1/m.
   3. **Timescale.** τ_median = a + b·r is fitted, giving v_eff = 1/b. The Methods text gives a = 3.22 min, b = 0.0228 min/µm (R² = 0.873, v_eff = 43.9 µm/min); m = −1.48 × 10⁻³ µm⁻¹ (L ≈ 675 µm, R² = 0.938).
   - These Methods fits use the **LENGTH-pooled** table (Table 1: r = 50…450 µm, n = 100, 98, 57, 23, 24).
   - Cell 2 also keeps a copy of the TIME-pooled table, which uses a different set of datasets.
4. **Side-specific length scale (Fig. 5D).**
   1. **Bin.** For each chosen side of a dataset (L = anterior, R = posterior), amplitudes are binned in 50 µm bins.
   2. **Fit.** ln(A_median) vs r is fitted with weights equal to the number of interfaces per bin, using at least 3 bins. This gives L_side = −1/m.
   3. **Pre-ablation curvature.** Taken at the last frame before ablation, over the same interfaces, within 500 µm. `k_abs_median_pre` is the **median** \|C\|; `k_abs_mean_pre` is also computed.
5. **Fig. 5D (cell 3).**
   - The plot shows `L_amp_side` against **`k_abs_median_pre`**, with the theory line (magenta) and a least-squares line (black dashed).
   - **Points:** 19 dataset sides. The 20 side codes entered in cell 1 include 3R, but 3R has no length scale and drops out.
   - **Printed statistics:** Spearman ρ = −0.661, p = 2.0 × 10⁻³; Pearson r = −0.592, p = 7.6 × 10⁻³.
   - **Mean instead of median.** Re-run with `k_abs_mean_pre` on the x-axis, everything else unchanged:
     - **Trend:** still negative and significant, but weaker. Spearman ρ = −0.533, p = 0.019; Pearson r = −0.535, p = 0.018.
     - **Point shifts:** most points move very little. The mean is pulled up by a few highly curved interfaces on sides that are otherwise flat: 2L 0.0039 → 0.0061, 8L 0.0056 → 0.0079, 6R 0.0018 → 0.0031 µm⁻¹.
     - **Reason it is weaker:** 2L and 8L have long length scales, and moving them right weakens the trend.
     - **Opposite shift:** 6L moves left, 0.0080 → 0.0062.

## Outputs
- **Figures:** the files listed in the panel table above.
- **Tables:** the binned profiles, per-dataset summary and `side_df` are printed in the notebook output but **not written to CSV**. The values behind Fig. 5D are in `side_df`, which exists only while the notebook is running. Columns:
  - `dataset`, `side`
  - `t_pre`, `n_pre`
  - `k_abs_mean_pre`, `k_abs_median_pre`, `k_abs_std_pre`
  - `n_amp_side`, `L_amp_side`

## Upstream / downstream
- **Upstream:** `Boundary_curvature_and_cell_outer_shell.ipynb`, which produces `boundaries/averaged_data.csv` for every timepoint of every experiment; the theory simulation (Decay_length).
- **Downstream:** none in code. Table 1 and the Methods values are copied from the printed output.

## Dependencies
Python 3.12.12 (conda environment `o3d`); `numpy`, `pandas`, `scipy` (`curve_fit`, `savgol_filter`, `spearmanr`, `linregress`), `matplotlib`.

## How to run
1. Run cell 1. When asked, enter the selections recorded in cell 2:
   - **Datasets for the TIME analysis:** `0,2,3,5,6,7,8,9,10,11,13,14,16,18,20,22`
   - **Datasets for the LENGTH analysis:** `0,2,3,5,6,7,8,10,11,12,14,18,20,22`
   - **Dataset+side codes for length vs pre-ablation curvature:** `0L,0R,2L,3L,3R,5L,5R,6L,6R,7L,7R,8L,8R,10L,11L,14L,18L,20R,20L,22R`
   - Cell 2 also notes why some sides are left out: 10R has only 3 interfaces, and 18R does not plateau within the imaging window.
2. Run cell 3 for Fig. 5D. It uses `side_df` from cell 1.
