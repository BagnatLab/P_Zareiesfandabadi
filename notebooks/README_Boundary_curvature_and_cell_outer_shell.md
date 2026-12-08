# Boundary_curvature_and_cell_outer_shell.ipynb

## Purpose
This is the core geometry step of the analysis. It takes the 3D cell surfaces from LimeSeg segmentation of notochord vacuolated cells and does two things:
1. **Interface curvature.** It finds each cell–cell interface, fits a sphere to it, and reports the curvature κ = 1/R with its propagated uncertainty.
2. **Outer shell.** It splits each cell's surface into the part that touches neighbors and the part that doesn't (the outer shell). For each cell it reports the centre of mass (COM), surface area, outer-shell area and fraction, and the local notochord diameter and circumference.

It is run **once per larva per timepoint** (one dataset folder each time). Its CSV outputs are read by the plotting and statistics notebooks listed below. The method is discussed in the paper. 

## Figure panels
This notebook makes no final figure panels itself. It produces the per-dataset data behind them:

| Output | Used for |
|---|---|
| `boundaries/*.ply` (interface point clouds) | Used to determine if a boundary is curved posteriorly (+ curvature) or anteriorly (- curvature). |
| `boundaries/averaged_data.csv` | Fig. 1E, 1F, 1G, and 1H. Fig. S1B, S1D, S1E, S1F, S1G, S1H, and S1I. Fig. S3C, Fig. 3E, and 3F.  Fig. 4B, 4D, S4A, and S4D.  Fig. 5A, 5B, 5C, and 5D (via the downstream notebooks) |
| `boundaries/outer_surfaces/outer_surface_MASTER.csv` | Fig. S3B, and S3C. Fig. S4A and S4D |
| `boundaries/curvature_vs_x_center.png`, QC plots | Quality control only (not in the paper) |

## Inputs
- **Data folder:** `p/New Folder/cell_<k>/T_1.ply`, one folder per segmented cell (LimeSeg output). Each file is a point cloud with normals, in voxel units.
- **Path:** `p` is hard-coded in the first cell. Set it to the dataset folder before running.

## Parameters
| Parameter | Value | Meaning |
|---|---|---|
| `x_convert`, `y_convert`, `z_convert` | 0.9099810 µm/voxel | Voxel → µm scaling (isotropic) |
| `base_threshold` (τ) | 2.0 | A point counts as part of an interface if it is closer to the neighbor than τ × the mean point spacing |
| Interface pre-filter | 200 µm | Cell pairs whose centroid distances from the origin differ by ≤ 200 µm are compared |
| Minimum interface size | 50 points | Applied both before and after normal filtering |
| `max_angle_diff_deg` (Δθ) | 55° | Normal filter: drop points whose normal is more than Δθ from the interface's mean normal |
| `NEIGHBOR_RADIUS_UM` | 200 µm | Neighbor search radius for outer-shell detection |
| `BOUNDARY_DISTANCE_UM` (δ) | 2.5 µm | Contact distance; points farther than δ from every neighbor are outer shell |
| `USE_MIN_X_NORMALIZATION` / `MANUAL_X_OFFSET` | False / 371.0 µm | AP-axis origin for the COM_x values in the MASTER CSV |
| `LOCAL_DIAMETER_X_WINDOW_UM` | 10 µm | AP window for collecting neighboring cells for the cross-section |
| `LOCAL_DIAMETER_SLICE_HALF_THICKNESS_UM` | 5 µm | Half-thickness of the cross-section slice |
| `LOCAL_DIAMETER_MIN_POINTS` | 100 | Fewest slice points needed for a diameter estimate |
| Diameter radius estimator | 90th percentile | Robust radius taken from the (y, z) slice |

## Processing steps
1. Load each cell's PLY and scale it to µm.
2. For every ordered cell pair (A, B), take the points of A that lie closer to B than the threshold. Keep the interface if it has at least 50 points.
3. Filter the interface points by normal direction (Δθ). Then fit a sphere by least squares (`scipy.optimize.least_squares`) to get the radius R and the fit RMSE.
4. Average the A→B and B→A fits into one value per interface.
5. Compute curvature κ = 1/R and its uncertainty σκ = RMSE/R².
6. Outer shell: build a KD-tree of neighbor points (within 200 µm). Each point of a cell farther than δ from all neighbors is outer shell.
7. Cell surface area comes from the convex hull. Outer-shell area = surface area × (fraction of points that are outer shell).
8. Local notochord diameter and circumference come from a (y, z) cross-section of the outer-shell points around each cell's COM_x.

## Outputs (written under `p/boundaries/`)
- **`<i>_<j>.ply`:** filtered interface point cloud for cells i and j (1-based; each pair saved once).
- **`averaged_data.csv`:** one row per interface. Columns: `name`, `x_center(um)`, `x_center_norm(um)` (x minus the minimum x in this dataset), `y_center(um)`, `z_center(um)`, `radius(um)`, `rmse`, `curvature(1/um)`, `error in curvature(1/um)`.
- **`curvature_vs_x_center.png`:** QC plot of curvature along the AP axis.
- **`outer_surfaces/cell_<k>_outer.ply`:** outer-shell point cloud for each cell.
- **`outer_surfaces/outer_surface_MASTER.csv`:** one row per cell. Columns: `cell_name`, `COM_x/y/z` (COM_x offset-normalized), `normalization_offset_x`, the point counts (total / boundary / outer / neighbor), `total_surface_area_um2`, `outer_surface_area_um2`, `outer_fraction`, `local_noto_diameter_um`, `local_noto_circumference_um`.

## Downstream code (reads these outputs)
`Fig1-curvature -plot.ipynb`, `growthRate-curvatureChange.ipynb`, `LOEO_analysis.ipynb`, `Fig1_pressure_proxy.ipynb`, `myosin_quantification.ipynb` (fig1/) · `Fig3.ipynb`, `Fig3_2.ipynb` (Fig3/Fig4) · `length_and_time_scales.ipynb`, `Asymmetries.ipynb`, `Fig5C.ipynb` (Fig5/)

## Dependencies
- Python 3.12.12 (conda environment `o3d`)
- `open3d`, `numpy`, `scipy`, `pandas`, `matplotlib`, `natsort` (standard library: `os`, `glob`, `copy`, `csv`, `math`)
- Upstream: Fiji + LimeSeg (Machado et al., 2019) for cell segmentation

## How to run
1. Activate the `o3d` environment.
2. Set `p` in cell 1 to the dataset folder.
3. Run all cells in order.

Open3D opens interactive 3D windows for visual checks. Close each one to continue.
