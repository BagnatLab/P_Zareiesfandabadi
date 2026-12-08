# Analysis notebooks

This repository contains the Jupyter notebooks used to quantify notochord vacuolated-cell geometry, interface curvature, cortical myosin and the response to two-photon ablation in zebrafish, and to produce the corresponding figure panels.

Each notebook has its own README in [`notebooks/`](notebooks/) describing its purpose, inputs, parameters, outputs, and which cell produces which figure panel. Notebook outputs (plots) have been stripped to keep the repository small.

## Repository layout

```
.
├── README.md              this file
├── environment.yml        Python dependencies used by the notebooks
└── notebooks/
    ├── <analysis>.ipynb   analysis notebook
    └── ReadMe_<analysis>.md   documentation for that notebook
```

## Figure panel index

| Panel | Notebook | Notes |
|---|---|---|
| Fig. 1C | [myosin_quantification](notebooks/myosin_quantification.ipynb) | Segmented interface signal; final image is a Fiji STD Z-projection |
| Fig. 1D | [Fig1-Volume-Plot](notebooks/Fig1-Volume-Plot.ipynb) | |
| Fig. 1E | [Fig1-curvature -plot](notebooks/Fig1-curvature%20-plot.ipynb) | |
| Fig. 1F, 1G | [Fig1_pressure_proxy](notebooks/Fig1_pressure_proxy.ipynb) | Uses myosin data from `myosin_quantification` |
| Fig. 1H | [growthRate-curvatureChange](notebooks/growthRate-curvatureChange.ipynb) | |
| Fig. 3E, 3F, 3G | [Fig3](notebooks/Fig3.ipynb) | |
| Fig. 3L | [Fig3L_volume_halfmax_response](notebooks/Fig3L_volume_halfmax_response.ipynb) | |
| Fig. 3M | [Fig3_2](notebooks/Fig3_2.ipynb) | Cell 12 is the version in the paper |
| Fig. 4B, 4D | [Fig3](notebooks/Fig3.ipynb) | |
| Fig. 5A, 5B | [Asymmetries](notebooks/Asymmetries.ipynb) | |
| Fig. 5C | [Fig5C](notebooks/Fig5C.ipynb) | |
| Fig. 5D | [length_and_time_scales](notebooks/length_and_time_scales.ipynb) | Interactive (`input()` prompts) |
| Fig. 5E | [Fig3_2](notebooks/Fig3_2.ipynb) | |
| Fig. S1A | [Fig1-Volume-Plot](notebooks/Fig1-Volume-Plot.ipynb) | |
| Fig. S1B | [Fig1-curvature -plot](notebooks/Fig1-curvature%20-plot.ipynb) | |
| Fig. S1C, S1D | [Fig1_pressure_proxy](notebooks/Fig1_pressure_proxy.ipynb) | |
| Fig. S1E, S1I | [growthRate-curvatureChange](notebooks/growthRate-curvatureChange.ipynb) | |
| Fig. S1F, S1G, S1H | [LOEO_analysis](notebooks/LOEO_analysis.ipynb) | |
| Fig. S2B, S2D, S2F, S2H, S2J | [Fig3](notebooks/Fig3.ipynb) | |
| Fig. S3A, S3B, S3C | [Fig3](notebooks/Fig3.ipynb) | |
| Fig. S3E | [2D_interface_segmentation_quantification](notebooks/2D_interface_segmentation_quantification.ipynb) | Cell 1 needs Cellpose (`cpsam`) |
| Fig. S3H | [Fig3_2](notebooks/Fig3_2.ipynb) | |
| Fig. S4A, S4B, S4D, S4E | [Fig3](notebooks/Fig3.ipynb) | |

### Upstream processing

[`Boundary_curvature_and_cell_outer_shell`](notebooks/Boundary_curvature_and_cell_outer_shell.ipynb) produces no panels itself. It converts LimeSeg 3D cell surfaces (Fiji; Machado et al., 2019) into the per-interface curvature (`boundaries/averaged_data.csv`) and outer-surface tables used by most notebooks above, and must be run first on each dataset.
