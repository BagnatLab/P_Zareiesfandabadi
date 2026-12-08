# 2D_interface_segmentation_quantification.ipynb

## Purpose
Segments the vacuolated cells and their cell–cell interfaces in a **single-plane (2D) time-lapse** of a two-photon ablation. It then measures, for each interface and each frame:
- interface shape: centreline, arc length, signed curvature
- cavin1b (membrane) and myosin intensity along the interface

Plotting cells turn these measurements into time courses relative to the pre-ablation state. The myosin fold-change plot is **Fig. S3E**.


## Figure panels
Cells are numbered from the top of the notebook, including empty cells.

| Cell | Panel / role | Output |
|---|---|---|
| Cell 1 | Cellpose segmentation of each frame | `…\New folder (4)\New folder\d55_f0.7_c-1\*_masks.tif` and `d55_f0.7_c-1_masks_movie.tif` |
| Cell 2 | Input and output paths, pixel size, punctured interface | – |
| Cell 3 | Interface tracing and metrics for every frame, with QC overlays | `…\outputs\qc_overlay\metrics\metrics_timeseries.csv`, `metrics_cells_timeseries.csv`, ribbons, overlays, label stacks |
| Cell 4 | Puncture-gap (hole) analysis of the punctured interface. Not in the paper | `…\qc_overlay\gap4_analysis_using_masks\…` |
| Cell 7 | Curvature change and myosin-change time courses. Not in the paper | `…\outputs\qc_overlayr\boundary_curvature_cavin_change`, `boundary_myosin_mean_int_change`, `boundary_myosin_int_per_um_change` (`.png/.pdf` + `plot_*.csv`) |
| Cell 9 | **Fig. S3E**: fold change in mean myosin intensity of each interface over time | `…\outputs\qc_overlayr\boundary_myosin_mean_int_foldchange.png/.pdf` |


## Inputs
Dataset: `D:\ablation\5-19-2025-3dpf-myosin\2025-05-19\New folder (4)`. This is a 3 dpf larva with cavin (membrane) and myosin channels, imaged in a single optical plane at 10 s per frame.
- **`cavin.tif`, `myosin.tif`:** 2D time-lapse stacks (T, Y, X), membrane and myosin channels.
- **`New folder\`:** the frames given to Cellpose (cell 1).
- **`New Folder\d55_f0.7_c-1\d55_f0.7_c-1_masks_movie.tif`:** the Cellpose label movie used by cell 3 (`MASK_STACK`).
- **Acquisition schedule** (cells 7 and 9; used to convert frame numbers to minutes):
  - 5 pre-ablation frames from 4:20:57, every 10 s
  - 176 post-ablation frames from 4:23:05, every 10 s
  - ablation at 4:22:32
  - So the frames are at −95 … −55 s, then +33 s onward.

## Parameters
| Parameter | Value | Cell | Meaning |
|---|---|---|---|
| `diameter`, `flow_threshold`, `cellprob_threshold` | 55 px, 0.7, −1 | 1 | Cellpose settings. Model `cpsam`, run on the GPU through the `cellpose` command line |
| `UM_PER_PX` | 0.5918876 µm/px | 2 | Pixel size |
| `PIVOT_BOUNDARY_IDX` | 4 | 2 | Index of the punctured interface (counted left to right). Positions are measured relative to it, and it is flagged `is_punctured` |
| `CAVIN_HALF_WINDOW`, `MYO_HALF_WINDOW` | 12 px | 3 | Half-width of the search window used to snap the interface centreline to the membrane / myosin signal |
| `MYO_MAX_SNAP_SHIFT_PX` | 5 px | 3 | Largest shift of the myosin line from the cavin line |
| `BOUNDARY_MAX_DIST_UM` | 35 µm | 3 | Largest frame-to-frame movement allowed when tracking an interface (stable IDs) |
| `LAPLACE_RMSE_MAX_PX`, `LAPLACE_MIN_ROWS`, `LAPLACE_MIN_ARC_UM` | 1.5 px, 14, 3 µm | 3 | Quality limits for the curvature estimate. Otherwise a derivative-based estimate is used |
| `ENABLE_REPAIR`, `H_WIN_T`, `H_SIGMAS` | True, 5, 3.5 | 7, 9 | Hampel filter: outliers more than 3.5 × MAD from a 5-frame moving median are replaced by that median |
| `SMOOTH_MODE`, `SMOOTH_WIN`, `SG_POLY` | sgolay, 15, 3 | 7, 9 | Savitzky–Golay smoothing of each interface's time course |
| `FOLD_MODE` | "fold" | 9 | Fold change, I(t) / I(first frame) |
| `SELECTED_BOUNDARIES` | 1–8 | 7, 9 | Interfaces plotted |
| `SHADE_START_MIN`, `SHADE_END_MIN` | −51 s, +13 s | 7, 9 | Grey band |
| `XLIM_LEFT`, `XLIM_RIGHT` | −1.7, 10 min | 7, 9 | x-axis range |

## Method
1. **Cell 1, segmentation.** Cellpose (cpsam) segments the vacuolated cells in each frame. The masks are stacked into a single label movie.
2. **Cell 3, interface tracing and measurement.** In each frame:
   1. **Find interfaces.** The near-vertical interfaces between neighbouring labels are found and tracked over time with stable IDs, relative to the punctured interface.
   2. **Centreline.** Each interface centreline is snapped to the cavin (membrane) signal. A ribbon (band of pixels) is built along it in the cavin and myosin channels.
   3. **Measurements.** For each ribbon:
      - arc length
      - signed curvature, from a fit to the centreline: a Laplacian fit, or a Kåsa circle fit
      - sum, mean and per-µm intensity of each channel
   4. **Output.** One row per interface per frame in `metrics_timeseries.csv`. Columns include `t`, `boundary_idx`, `x_center_um`, `is_punctured`, `final_curv_signed_um_cavin`, `mean_int_myosin`, `sum_int_myosin`, `int_per_um_myosin`.
3. **Cell 9, Fig. S3E.** For each interface:
   1. **Times.** Frame numbers are converted to minutes relative to the ablation time.
   2. **Clean the signal.** The Hampel filter, then Savitzky–Golay smoothing, are applied to `mean_int_myosin`.
   3. **Fold change.** The fold change is taken relative to the interface's first frame.
   4. **Plot.** Traces are coloured by position relative to the punctured interface.

## Outputs
- **`…\outputs\qc_overlay\metrics\metrics_timeseries.csv`:** per-interface, per-frame measurements from cell 3. This is the input to cells 4, 7 and 9.
- **`…\outputs\qc_overlayr\plot_boundary_myosin_mean_int_foldchange_only.csv`:** the values plotted in Fig. S3E. Columns:
  - `Time (min)`
  - `FC Mean Myosin — B<k>` and `Position (μm) — B<k>` for interfaces 1–10, with positions relative to the punctured interface 4
  - `settings_json`: all settings used
- **`…\outputs\qc_overlayr\boundary_myosin_mean_int_foldchange.png/.pdf`:** Fig. S3E.
- Cell 7 writes the other change plots, each with a matching `plot_*_only.csv`.

## Upstream / downstream
- **Upstream:** the cavin and myosin TIFF stacks exported from the microscope file in Fiji, and Cellpose (cell 1).
- **Downstream:** none.

## Dependencies
- Python 3.12.12 (conda environment `o3d`); `numpy`, `pandas`, `scipy`, `scikit-image`, `tifffile`, `matplotlib`.
- **Cell 1 needs `cellpose` with the `cpsam` model**. Run cell 1 from an environment that has Cellpose, or skip it and use the existing masks movie.

## How to run
1. Set the paths in cells 1 and 2.
2. Run cell 1 (in an environment with Cellpose), then cells 2 and 3.
3. Run cell 9 for Fig. S3E. Cell 9 reads only `metrics_timeseries.csv`, so it can be re-run on its own.
