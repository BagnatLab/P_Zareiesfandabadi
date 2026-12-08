# Fig3L_volume_halfmax_response.ipynb

## Purpose
Measures how quickly the non-ablated cells around an ablation site respond, using their volume. For each cell, the notebook:
1. computes its percent volume change over time, relative to its volume just before ablation
2. finds the time at which that change first reaches half of its maximum (the **half-max time**)

Plotted against each cell's distance from the puncture, these half-max times are the experimental dots in **Fig. 3L**.

**The theoretical pressure-propagation front in Fig. 3L is not made here.** It comes from the simulation (see the theory supplement). The dots were placed on it outside this notebook.

## Figure panels
Cells are numbered from the top of the notebook, including the markdown cell.

| Cell | Panel | Output |
|---|---|---|
| Cell 4 | Data behind Fig. 3L: half-max time of every cell | `Fig3L_halfmax_times_per_cell.csv`, `Fig3L_percent_volume_change_traces.csv` |
| Cell 5 | **Fig. 3L** (experimental dots): half-max time vs distance to puncture | `Fig3L_halfmax_time_vs_position.png/.pdf` |
| Cell 5 | Not in the paper (QC): percent volume change of every cell over time, with its half-max point | `Fig3L_volume_traces_with_halfmax.png/.pdf` |

## Inputs
- **Dataset:** `D:\ablation\9-19-24-col8-gfp-caax-3dpf\2024-09-19\New folder (5)`
  - 3 dpf, col8a1a:GFP-CAAX, single ablation.
  - A copy is in `D:\data_code_for_paper\New folder (7)\New folder (7)`.
- **Timepoints:** `T_-1` (before ablation) and `T_1` … `T_10` (after ablation). Each folder holds `Results.csv`, the LimeSeg table for that timepoint.
  - **Columns used:** `Real Volume` (µm³), and `x_center_norm(um)`.
  - `x_center_norm(um)` is the cell's AP position relative to the puncture (puncture at 0). It is read from `T_-1` only, the only file that has it.
- **Cell matching:** cells are matched across timepoints **by row order**: row k is the same cell in every `Results.csv`. Each table has 30 rows. The LimeSeg cell names differ between timepoints, so they cannot be used for matching.
- **Times:**
  - Entered as minutes.seconds, relative to ablation: −3.33, 1.14, 3.14 … 19.14. So −3.33 means −3 min 33 s, i.e. −3.55 min.
  - A t = 0 point is inserted, with the pre-ablation volume.

## Parameters
| Parameter | Value | Meaning |
|---|---|---|
| `MIN_RESPONSE_PCT` | 0.10 % | Cells whose maximum \|ΔV\| after ablation is below this count as not responding and are skipped |
| `MAX_RESPONSE_PCT` | 20 % | Cells whose maximum \|ΔV\| is above this count as punctured or damaged and are skipped |
| `HALFTIME_FRAC_OF_FIRST_DT`, `MIN_HALFTIME_FALLBACK` | 0.5, 0.2 min | Half-times shorter than max(0.2 min, 0.5 × first frame interval) are dropped as instantaneous. Here the limit is 0.617 min |
| `MAX_ANALYSIS_TIME_MIN` | None | The whole recording (to 19.2 min) is used |

## Method
1. **Percent volume change:** ΔV(t) = (V(t) − V₀) / V₀ × 100, where V₀ is the cell's volume at `T_-1`.
2. **Half-max time:**
   - Take the largest \|ΔV\| over t ≥ 0. The half-max level is half of that.
   - The half-max time is the first time \|ΔV\| crosses that level, interpolated linearly between frames. Swelling and shrinking cells are both included.
   - Half-times are computed from the raw values. The Savitzky–Golay smoothing in cell 5 only affects how the traces are drawn.
3. **Filtering:** keep the cell only if its maximum \|ΔV\| is between 0.1 % and 20 % and its half-time is at least 0.617 min.

## Outputs
All outputs are written to `Fig4/Fig3L_outputs/`.
- **`Fig3L_halfmax_times_per_cell.csv`:** one row per cell. These are the values behind the Fig. 3L dots. Columns:
  - `cell_row`: row in every `Results.csv`
  - `cell_name_T-1`: LimeSeg name at `T_-1`
  - `x_center0_um`: distance to puncture (µm)
  - `max_abs_dV_pct`: maximum \|ΔV\| (%)
  - `dV_end_pct`: ΔV at the last timepoint (%)
  - `t_half_min`: half-max time (min)
  - `dV_at_half_pct`: ΔV at the half-max point (%)
  - `included_in_Fig3L`
  - `excluded_reason`
- **`Fig3L_percent_volume_change_traces.csv`:** ΔV (%) for every cell at every timepoint, in long format. Columns: `cell_row`, `x_center0_um`, `time_min`, `dV_pct`.
- **Figures:** `Fig3L_halfmax_time_vs_position.png/.pdf` and `Fig3L_volume_traces_with_halfmax.png/.pdf`.

## Upstream / downstream
- **Upstream:** Fiji + LimeSeg, which produce the per-timepoint `Results.csv`. `x_center_norm(um)` was added to `T_-1/Results.csv` by hand on 2/28/2025, with the puncture at 0.
- **Downstream:** none in code. The half-max times were overlaid on the simulated propagation front to make Fig. 3L.

## Dependencies
Python 3.12.12 (conda environment `o3d`); `numpy`, `pandas`, `scipy`, `matplotlib`.

## How to run
1. Check `BASE_FOLDER` in cell 2.
2. Run all cells.

