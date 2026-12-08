# Fig1_pressure_proxy.ipynb

## Purpose
Combines signed interface curvature with cortical myosin signal density to estimate the pressure difference across each cell–cell interface: ΔP ∝ C × myosin density. It then integrates these differences along the AP axis to get a tissue-scale pressure profile. Data: fish 3 at 3 dpf and 5 dpf (72 and 120 hpf).

## Figure panels
Cells are numbered from the top of the notebook, including empty cells.

| Cell | Panel | What it plots | Output name |
|---|---|---|---|
| Cell 1 or Cell 2 | **Fig. 1F** | Inferred ΔP per interface along AP, 72 vs 120 hpf | `pressure_AP_change_method1_AP_overlay_pressure` |
| Cell 3 | **Fig. 1G** | Integrated pressure profile along AP, scaled to 0–1 for each day | `global_pressure_profile_overlay_3dpf_5dpf` |
| Cell 6 | **Fig. S1C** | Myosin signal density along AP | `AP_overlay_myosin_3v5` |
| Cell 6 | **Fig. S1D** | Interface curvature along AP | `AP_overlay_curvature_3v5` |
| Cells 1/2 | Not in the paper | ΔP(5 dpf) − ΔP(3 dpf) along AP | `pressure_AP_change_method2_delta_pressure_vs_AP` |
| Cells 4, 5 | Not in the paper | Integrated profile, mean-centred rather than scaled (cell 5 uses two y-axes) | `global_pressure_profile_overlay_3dpf_5dpf_mean_centered` |

Cells 1 and 2 make the same figures and save them under the **same names**. Cell 1 draws both days on one y-axis; cell 2 gives each day its own y-axis. Whichever ran last is the file on disk. Cells 4 and 5 also overwrite each other. Cell 7 is empty.

## Inputs
- **Curvature:** `D:\F0-tg-cavin1b-cfos-myl12.1-gfp-tgki-cavin1b-mscarlet\{3dpf,5dpf}\fish3\New folder (2)\boundaries\averaged_data.csv`, from `Boundary_curvature_and_cell_outer_shell.ipynb`. Columns: `name`, `x_center_norm(um)`, `radius(um)`, `rmse`, `curvature(1/um)`, `error in curvature(1/um)`.
- **Myosin:** `...\{3dpf,5dpf}\fish3\New folder (2)\intensities_myosin.csv`, from `myosin_quantification.ipynb` (`Fig3/`).
  - Interfaces are matched on `Cell Pair` (equal to `name` in the curvature file).
  - `Intensity per Area (AU/µm²)` is used as the myosin signal density when `USE_DENSITY = True`.

## Curvature sign convention
`curvature(1/um)` is always positive. The sign is stored in `radius(um)`: negative radius gives negative curvature.
- Cells 1–5 use the **signed** curvature.
- Cell 6 sets `k_signed = k`, so **S1D shows unsigned curvature** \|C\|.

## Parameters
| Parameter | Value | Meaning |
|---|---|---|
| `USE_DENSITY` | True | Myosin = intensity per boundary area. False would use the mean intensity |
| `RMSE_THRESHOLD` | None → automatic | Q3 + 1 × IQR of `rmse` per file. Interfaces above it are removed |
| `RADIUS_THRESHOLD` | 1000 µm | Interfaces with \|R\| ≥ 1000 µm are set to curvature 0 |
| `WINDOW_POINTS` | 11 | Running window (centre ± 5 interfaces, sorted by AP) for the mean line (cells 1, 2, 6) |
| `BOOTSTRAP_N`, `BOOTSTRAP_CI`, `RNG_SEED` | 1000, 95%, 7 | Shaded band = 95% bootstrap CI of the window mean (cells 1, 2, 6) |
| `PRESSURE_WINDOW_POINTS` | 10 | Defined in cells 3–5 but never used |

## Processing steps
1. For each day, filter and sign the curvature, then merge it with the myosin table by interface name.
2. Local pressure difference: ΔP_i = C_i × myosin_i (arbitrary units).
3. **Fig. 1F:** ΔP plotted against AP, each day on its own AP axis. Running-window mean with a 95% bootstrap CI band.
4. **Fig. 1G:**
   - Sort interfaces by AP and integrate with the trapezoid rule: P_i = P_{i−1} − ½(ΔP_i + ΔP_{i−1})·(x_i − x_{i−1}).
   - Propagate the curvature error at each step: σ_P,i = √(σ_P,i−1² + (myosin_i · σ_C,i · Δx)²).
   - Rescale each day to 0–1.
5. **Fig. S1C / S1D:** myosin density and \|C\| against AP, using the same running-window mean and bootstrap band.

## Outputs
Unless noted, files are written to `...\5dpf\fish3\New folder (2)\boundaries\`.
- **`pressure_AP_change_merged.csv`:** one row per interface present at both 3 and 5 dpf. Columns: `name`, then `x_`, `curvature_`, `myosin_` and `pressure_` for each day (`_3dpf`, `_5dpf`), then `delta_curvature`, `delta_myosin`, `delta_pressure`. These are the values plotted in Fig. 1F.
- **`pressure_AP_change_method1_AP_overlay_pressure.png/.pdf`:** Fig. 1F.
- **`pressure_AP_change_method2_delta_pressure_vs_AP.png/.pdf`:** not in the paper.
- **Fig. 1G (cell 3):**
  - `global_pressure_profile_overlay_3dpf_5dpf.png/.pdf`
  - an EPS copy, saved as `global_pressure_profile_overlay_3dpf_5dpf.eps`
  - the plotted values: `global_pressure_profile_overlay_3dpf_5dpf_3dpf_profile.csv` and `..._5dpf_profile.csv`, with columns `x_<d>dpf`, `global_norm_<d>dpf`, `global_norm_err_<d>dpf`
- **Cells 4/5:** the same kind of files with the suffix `_mean_centered`.
- **Fig. S1C / S1D (cell 6):** `AP_overlay_curvature_3v5.png/.pdf` and `AP_overlay_myosin_3v5.png/.pdf`, written to the **notebook's folder** (`Fig3/`).

## Upstream / downstream
- **Upstream:** `Boundary_curvature_and_cell_outer_shell.ipynb` (curvature) and `myosin_quantification.ipynb` (myosin).
- **Downstream:** none.

## Dependencies
Python 3.12.12 (conda environment `o3d`); `numpy`, `pandas`, `matplotlib`.

## How to run
1. Check the four file paths at the top of each cell.
2. Run cell 1 **or** cell 2 for Fig. 1F, whichever version is in the paper. Run cell 3 for Fig. 1G and cell 6 for Fig. S1C/S1D.

Each cell is self-contained, so they can be run in any order.
