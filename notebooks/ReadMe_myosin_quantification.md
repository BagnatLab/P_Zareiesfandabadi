# myosin_quantification.ipynb

## Purpose
Measures the cortical non-muscle myosin-2 signal on each vacuolated cell–cell interface (myl12.1-GFP channel) in 3D. The notebook:
1. builds a labelled 3D mask of all cells from the LimeSeg point clouds
2. finds the voxels that lie on the interface between each pair of neighbouring cells
3. reports the summed, mean and per-area myosin intensity for each interface, under the same `i_j` names used in `averaged_data.csv`

## Figure panels
Cells are numbered from the top of the notebook, including empty cells.

This notebook makes the myosin data behind the panels. The final plots are made in `Fig1_pressure_proxy.ipynb`.

| Output | Used for |
|---|---|
| `intensities_myosin.csv` (3 dpf and 5 dpf, fish 3) | **Fig. S1C** (myosin density along AP), **Fig. 1F** (ΔP = C × myosin), **Fig. 1G** (integrated pressure) |
| `segmented_signal_just_boundaries_myosin.tif` | **Fig. 1C**: myosin signal on the segmented interfaces at 72 and 120 hpf. The paper image is a standard-deviation Z-projection made in Fiji (`STD_segmented_signal_just_boundaries_myosin.tif/.png`) |
| `boundary_pair_visualizations/` (cell 7) | Quality control only: orthogonal projections and z-slices of example interfaces |

## Inputs
Per dataset folder (`path`). Data: `D:\F0-tg-cavin1b-cfos-myl12.1-gfp-tgki-cavin1b-mscarlet\{3dpf,5dpf}\fish3\New folder (2)`.
- **`New Folder/cell_<k>/T_1.ply`:** LimeSeg surface point cloud for each cell, in XY-pixel units (z scaled by the same factor).
- **`myosin.tif`:** 3D myosin channel (Z, Y, X). `cavin.tif` is the cavin1b-mScarlet channel and is only present at 5 dpf.
- **`boundaries/averaged_data.csv`:** from `Boundary_curvature_and_cell_outer_shell.ipynb`. Only its `name` column is used, as the list of interfaces to measure.

**Cell labels** are assigned in natural-sort order of the `cell_<k>` folders, starting at 1. This matches the `i_j` numbering in `averaged_data.csv`. As a check, the x-positions of the interfaces in `intensities_myosin.csv` and `averaged_data.csv` agree to within about 1 µm for all 230 (3 dpf) and 232 (5 dpf) interfaces.

## Parameters
| Parameter | Value | Meaning |
|---|---|---|
| `x_pixel_size`, `y_pixel_size` | 0.7279848 µm | XY voxel size |
| `z_pixel_size` | 2.0 µm | Z step |
| `ANISOTROPY` | 2.75 | z index = z (in XY pixels) / 2.75, roughly 2.0 / 0.728 |
| `ROUNDING_MODE` | round | How point coordinates are turned into voxel indices |
| `STRUCT2D` | 4 × 4 | 2D closing element applied to the union of all cells, slice by slice |
| `KERNEL_SIZE`, `CLOSE_ITERS` | 7 × 7 ellipse, 1 | Per-cell closing used only for `filled_labels_uint8.tif` |
| `threshold_microns` | 2.0 µm | Interface half-thickness. A voxel is on interface (a, b) if it lies within 2 µm of both cell a and cell b |
| `bbox_margin_microns` | 3.0 µm | Margin added around each cell pair's bounding box |
| `LABELS_TIF` / `mask_path` | `closed_labels_uint8.tif` | Label volume used for the interface geometry |
| `CELL_ID`, `APPLY_EROSION` | None, False | Cell 3 masks all interfaces and does not erode them |

## Processing steps
1. **Cell 1: label masks.** Convert each cell's point cloud to voxel indices and paint it into one label volume, using the shape of the image stack.
   - Slice by slice, close the union of all cells.
   - Give each newly filled pixel the label of its nearest cell, giving `closed_labels`.
   - Optionally hole-fill each cell, giving `filled_labels`.
2. **Cell 2: interface band** (used for the Fig. 1C image).
   - Interface seeds = voxels whose 6-connected neighbour belongs to a different cell. Seeds next to background are excluded.
   - Dilate the seeds with a 2 µm ellipsoid (accounting for the different Z voxel size) and clamp to the union mask.
   - Give each band voxel the ID of its cell pair.
3. **Cell 3: masked signal.** Zero `myosin.tif` everywhere outside the 2 µm interface band. The result is the stack projected for Fig. 1C.
4. **Cell 4: per-interface measurement.** For each `i_j` in `averaged_data.csv`:
   - Crop the pair's bounding box (+3 µm) and compute the distance (in µm, with the different Z voxel size) from cell i and from cell j.
   - Interface voxels = within 2 µm of **both** cells.
   - Sample the image on those voxels and keep zeros. Report the sum, the mean, and the intensity per area = sum ÷ (voxel count × XY pixel area).
5. **Cell 7: QC figures** for the pairs listed in `PAIRS_TO_CHECK`.

## Outputs
Unless noted, files are written to the dataset folder (`path`).
- **Cell 1:** `New Folder/segmentation_data_uint8.npz`, `closed_union_mask.tif`, `closed_labels_uint8.tif`, `filled_labels_uint8.tif`.
- **Cell 2:** `cellcell_boundaries_bin_2.0um.tif`, `cellcell_boundaries_id_uint32_2.0um.tif`, `cellcell_boundaries_id_map_2.0um.csv` (columns `boundary_id`, `cell_a`, `cell_b`).
- **Cell 3:** `segmented_signal_just_boundaries_<channel>.tif`.
- **Cell 4:** `intensities_<channel>.csv`, one row per interface. This is the table used downstream. Columns:
  - `Cell Pair`
  - `Boundary Voxels (count)`
  - `Boundary Area (µm²)`: voxel count × XY pixel area. This is an operational area, not a true surface area
  - `Sum intensity on boundary (AU)`
  - `Mean intensity on boundary (AU)`
  - `Intensity per Area (AU/µm²)`: used as the myosin signal density
  - `Frac boundary voxels > 0`, `Frac boundary voxels == 0`
  - `Non-finite dropped (count)`
  - `Average X Position (µm)`
  - `Processing Time (s)`
- **Cell 7:** `boundary_pair_visualizations/pair_<a>_<b>/…png`, written to the notebook's folder (`Fig3/`).

## Upstream / downstream
- **Upstream:** Fiji + LimeSeg (the point clouds) and `Boundary_curvature_and_cell_outer_shell.ipynb` (the interface list).
- **Downstream:**
  - `Fig1_pressure_proxy.ipynb` (`Fig3/`) reads `intensities_myosin.csv` for Fig. 1F, 1G and S1C.
  - The STD projection of `segmented_signal_just_boundaries_myosin.tif` (Fiji) gives Fig. 1C.

## Dependencies
Python 3.12.12 (conda environment `o3d`); `open3d`, `numpy`, `scipy`, `scikit-image`, `tifffile`, `opencv-python` (`cv2`), `pandas`, `matplotlib`; Fiji for the STD Z-projection.

## How to run
Run the steps below once for each dataset (3 dpf and 5 dpf).
1. Set the dataset folder **in every cell**: `path` in cells 1 and 3, `base_path` in cells 4 and 7. As saved, cells 1–4 point to 5 dpf and cell 7 to 3 dpf.
2. Set the image files:
   - In cell 1, `image_path` only supplies the stack shape, so either channel works. At 3 dpf only `myosin.tif` exists.
   - In cell 4, set `image_path` to **`myosin.tif`** to produce `intensities_myosin.csv`. As saved, it points to `cavin.tif`, which produces `intensities_cavin.csv` instead.
3. Run cells 1 → 2 → 3 → 4 in order, in the same session. Cell 2 uses variables defined in cell 1.
4. Optionally, run cell 7 for the QC figures.
5. In Fiji, open `segmented_signal_just_boundaries_myosin.tif` and run *Image › Stacks › Z Project… › Standard Deviation* for the Fig. 1C image.
