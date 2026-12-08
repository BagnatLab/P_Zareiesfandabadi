# Fig3_2.ipynb
## Purpose
Quantifies how much volume the **punctured** vacuolated cells lose after two-photon ablation, pooling many ablation experiments:
- pooled volume-loss time course with single- and bi-exponential fits (Fig. 3M)
- volume loss at each developmental stage (Fig. 5E)
- volume loss after cytochalasin D vs DMSO injection (Fig. S3H)

## Figure panels
Cells are numbered from the top of the notebook, including empty cells.

| Cell | Panel | Output (written to `Fig4/`) |
|---|---|---|
| Cell 12 | **Fig. 3M**: percent volume change of punctured cells, pooled over 48, 72 and 96 hpf, with a bi-exponential fit | `pooled_volume_loss_all_dpf.png/.pdf` |
| Cell 8 | **Fig. 5E**: violin plot of punctured-cell volume change by stage, 48–240 hpf | `violin_volume_change_by_dpf_last_20min.png/.pdf` |
| Cell 7 | **Fig. S3H**: violin plot of punctured-cell volume change, CytoD vs DMSO at 48 hpf | `violin_per_cell_volume_change_groups_clamp_20min_excluded_vac-frag.png/.pdf` |
| Cells 9, 11 | Earlier versions of cell 12. Not used | Same file name as cell 12 |
| Cell 10 | Notes, not code | – |

Cells 9, 11 and 12 all save to `pooled_volume_loss_all_dpf.png/.pdf`, so whichever runs last overwrites the file. **Cell 12 is the version in the paper**:

## Inputs
Each timepoint of each experiment is one LimeSeg `Results.csv`; the column `Real Volume` is used.
- **Two locations:** the notebook reads every file from the original data folders under `D:\ablation\`. The copies archived for the paper are under `D:\data_code_for_paper\`.
- **Reading the tables below:**
  - Each row is one experiment, named as in cells 7 and 8 (`name`).
  - To find a file's archive copy, replace the original folder with the archive folder. The timepoint subfolders inside keep their names. A few differ only in capitalisation (e.g. `New folder (7)` → `New Folder (7)`), which Windows ignores.
- **Per-file list:** `Fig3_2_path_map.csv`, next to this README, lists every file separately. Columns:
  - panel, experiment, timepoint index and time (min)
  - the notebook variable that loads it (`path<N>`, `cont_path<N>`, `cytoD_path<N>`)
  - original path and archive path
  - the punctured-cell row indices
- **Running from the archive:** the paths are typed into cells 1, 3, 4 and 5 (`pd.read_csv(...)`). Cell 6 is empty. To run the notebook on the archived data, replace them using this map.
- **Times** are acquisition times relative to ablation, in decimal minutes. Some lists were converted from min.sec by hand. Others are converted in the cell with `int(t) + (t − int(t))·100/60`.

### Fig. 3M and Fig. 5E, 48–96 hpf: archived in `D:\data_code_for_paper\New folder (7)`
All 19 experiments (138 files) are in the archive.

| Stage | Experiment (`name`) | Original folder (`D:\ablation\…`) | Archive folder (`D:\data_code_for_paper\…`) | Timepoint subfolders (or files), in time order |
|---|---|---|---|---|
| 2 dpf | `2dpf_cftr_fish1_cells13_15` | `ABTZL-cftr-hsp-h2a-tdtom-col8a1a-gfpCaax-2dpf\fish1` | `New folder (7)\New folder (3)` | `T_-1`, `T_1`, `T_2`, `T_6`, `T_7`, `T_8`, `T_9` |
| 2 dpf | `2dpf_cftr_fish2_cells0_1` | `ABTZL-cftr-hsp-h2a-tdtom-col8a1a-gfpCaax-2dpf\fish2` | `New folder (7)\New folder (4)` | `T_-1`, `T-2`, `T-3`, `T-4`, `T-5`, `T-6` |
| 2 dpf | `2dpf_11-11_cmn-col9-col8_fish1_cells3_7_9` | `Vac_ablation_two_photon\2022-11-11\cmn-tdt-col9a2gfpcaax-col8gfpcaax_2dpf\New folder` | `New folder (7)\New folder (6)` | `Pre_ablation`, `post_ablation_T1`, `post_ablation_T2` |
| 2 dpf | `2dpf_11-11_Tgki_cavin1b_fish1_cell12` | `Vac_ablation_two_photon\2022-11-11\Tgki_(cavin1b-mscarlet_vps11;nfatc;gal4;;uas;rab32a_2dpf\fish1` | `New folder (7)\New folder (10)` | `PreAblation`, `PostAblationT1`, `PostAblationT2`, `PostAblationT3`, `PostAblationT4` |
| 2 dpf | `2dpf_11-11_cmn-col9-col8_fish1-1_cell6` | `Vac_ablation_two_photon\2022-11-11\Tgki_(cavin1b-mscarlet_vps11;nfatc;gal4;;uas;rab32a_2dpf\fish1-1` | `New folder (7)\New folder (11)` | `Pre`, `PostT1`, `PostT2`, `PostT3`, `PostT4` |
| 2 dpf | `2dpf_9-18-24_cell29` | `9-18-24-col8-gfp-caax-2dpf\2024-09-18\New folder\New folder (2)` | `New folder (7)\New folder (23)\New folder (2)` | `New folder`, `New folder (2)`, `New folder (3)`, `New folder (4)`, `New folder (5)`, `New folder (6)`, `New folder (7)`, `New folder (8)` |
| 3 dpf | `3dpf_cftr_fish1_cells12_14` | `ABTZL-cftr-hsp-h2a-tdtom-col8a1a-gfpCaax-3dpf\fish1` | `New folder (7)\New folder` | `T_-1`, `T_1`, `T_2`, `T_3`, `T_4`, `T_5`, `T_6` |
| 3 dpf | `3dpf_cftr_fish2_cells17_18` | `ABTZL-cftr-hsp-h2a-tdtom-col8a1a-gfpCaax-3dpf\fish2` | `New folder (7)\New folder (2)` | `T_-1`, `T_1`, `T_2`, `T_3`, `T_4`, `T_5`, `T_6` |
| 3 dpf | `3dpf_cftr_9-19-24_cells7_9` | `9-19-24-col8-gfp-caax-3dpf\2024-09-19\New folder (6)` | `New folder (7)\New folder (5)` | `New folder`, `New folder (2)`, `New folder (3)`, `New folder (4)`, `New folder (5)`, `New folder (6)`, `New folder (7)`, `New folder (8)`, `New folder (9)`, `New folder (10)`, `New folder (11)`, `New folder (12)`, `New folder (13)`, `New folder (14)`, `New folder (15)` |
| 3 dpf | `3dpf_col8_fish3_cell16` | `col8a1a-gfpcaax-3dpf\fish3` | `New folder (7)\New folder (12)` | `T-02`, `T-04`, `T-05`, `T-13`, `T-14`, `T-15`, `T-16`, `T-17`, `T-18`, `T-19` |
| 3 dpf | `3dpf_col8_cmn_fish?_cells15_16` | `col8a1a-gfpcaax-cmn-tdtomato-3dpf` | `New folder (7)\New folder (13)` | `T_-1`, `T_1`, `T_2` |
| 3 dpf | `3dpf_9-10-24_cells2_5` | `9-10-2024-col8-gfp-caax-3dpf\2024-09-10\New folder (3)` | `New folder (7)\New folder (15)` | `New Folder`, `New Folder (2)`, `New Folder (3)`, `New Folder (4)`, `New Folder (5)`, `New Folder (6)`, `New Folder (7)`, `New Folder (8)`, `New Folder (9)`, `New Folder (10)`, `New Folder (11)` |
| 3 dpf | `3dpf_3dpf-gfpcaax-h2a-tdtom_cells51_53` | `3dpf-gfpcaax-h2a-tdtom\New folder (2)` | `New folder (7)\New folder (16)` | `T_-1`, `T_1`, `T_2`, `T_3`, `T_4`, `T_5`, `T_6`, `T_7`, `T_8` |
| 4 dpf | `4dpf_col8_cftr_fish1_cell7` | `4dpf\col8(gfpcaax)-cftr-h2a-tdtom\New folder (4)` | `New folder (7)\New folder (18)` | `T_-1`, `T_1`, `T_2`, `T_3`, `T_4`, `T_5`, `T_6` |
| 4 dpf | `4dpf_5-20-2025_myo_fish2_cells4_6` | `5-20-2025-4dpf-myosin\2025-05-20\New folder (2)` | `New folder (7)\New folder (19)` | `T_-2`, `T_-1`, `T_1`, `T_2`, `T_3`, `T_4`, `T_5`, `T_6` |
| 4 dpf | `4dpf_5-20-2025_myo_fish3_cell4` | `5-20-2025-4dpf-myosin\2025-05-20\New folder (3)` | `New folder (7)\New folder (20)` | `T_-2`, `T_-1`, `T_1`, `T_2`, `T_3`, `T_4`, `T_5`, `T_6`, `T_7`, `T_8`, `T_9` |
| 4 dpf | `4dpf_5-20-2025_myo_fish4_cells4_6` | `5-20-2025-4dpf-myosin\2025-05-20\New folder (4)` | `New folder (7)\New folder (21)` | `T_-2`, `T_-1`, `T_1`, `T_2`, `T_3` |
| 4 dpf | `4dpf_cmn-col9-col8_bent_notochord_cells6_9` | `cmn-tdtomato-col9gfpcaax-col8a1agfpcaax-4dpf\fine-ablatin-harsh-response-bent-notochord` | `New folder (7)\New folder (24)` | `-1`, `1`, `2`, `3` |
| 4 dpf | `4dpf_TGKI_cmn-col8_2024-12-01_cells4_5_6` | `TGKI-cmn-tdtom-col8-gfpcaax-4dpf\2024-12-01\New folder (3)` | `New folder (7)\New folder (26)` | `New folder`, `New folder (2)`, `New folder (3)`, `New folder (4)`, `New folder (5)`, `New folder (6)`, `New folder (7)` |

`New folder (7)` is not only for volume tracking. It also holds ablation experiments used for other figures (curvature, asymmetry and length/time-scale analyses, and Fig. S2), which `Fig3_2.ipynb` does not use. Only the subfolders listed in the table above are used here.

**Matching list for all 26 subfolders of `New folder (7)`.** Each archive subfolder was matched to its original folder by comparing the `Results.csv` files byte for byte.

| Archive subfolder (`D:\data_code_for_paper\New folder (7)\…`) | Original folder (`D:\ablation\…`) | Used in `Fig3_2.ipynb` |
|---|---|---|
| `New folder` | `ABTZL-cftr-hsp-h2a-tdtom-col8a1a-gfpCaax-3dpf\fish1` | Yes: `3dpf_cftr_fish1_cells12_14` |
| `New folder (2)` | `ABTZL-cftr-hsp-h2a-tdtom-col8a1a-gfpCaax-3dpf\fish2` | Yes: `3dpf_cftr_fish2_cells17_18` |
| `New folder (3)` | `ABTZL-cftr-hsp-h2a-tdtom-col8a1a-gfpCaax-2dpf\fish1` | Yes: `2dpf_cftr_fish1_cells13_15` |
| `New folder (4)` | `ABTZL-cftr-hsp-h2a-tdtom-col8a1a-gfpCaax-2dpf\fish2` | Yes: `2dpf_cftr_fish2_cells0_1` |
| `New folder (5)` | `9-19-24-col8-gfp-caax-3dpf\2024-09-19\New folder (6)` | Yes: `3dpf_cftr_9-19-24_cells7_9` |
| `New folder (6)` | `Vac_ablation_two_photon\2022-11-11\cmn-tdt-col9a2gfpcaax-col8gfpcaax_2dpf\New folder` | Yes: `2dpf_11-11_cmn-col9-col8_fish1_cells3_7_9` |
| `New folder (7)` | `9-19-24-col8-gfp-caax-3dpf\2024-09-19\New folder (5)` | No: other figures |
| `New folder (8)` | `9-19-24-col8-gfp-caax-3dpf\2024-09-19\New folder (2)` | No: other figures |
| `New folder (9)` | `9-19-24-col8-gfp-caax-3dpf\2024-09-19\New folder\left` | No: other figures |
| `New folder (10)` | `Vac_ablation_two_photon\2022-11-11\Tgki_(cavin1b-mscarlet_vps11;nfatc;gal4;;uas;rab32a_2dpf\fish1` | Yes: `2dpf_11-11_Tgki_cavin1b_fish1_cell12` |
| `New folder (11)` | `Vac_ablation_two_photon\2022-11-11\Tgki_(cavin1b-mscarlet_vps11;nfatc;gal4;;uas;rab32a_2dpf\fish1-1` | Yes: `2dpf_11-11_cmn-col9-col8_fish1-1_cell6` |
| `New folder (12)` | `col8a1a-gfpcaax-3dpf\fish3` | Yes: `3dpf_col8_fish3_cell16` |
| `New folder (13)` | `col8a1a-gfpcaax-cmn-tdtomato-3dpf` | Yes: `3dpf_col8_cmn_fish?_cells15_16` |
| `New folder (14)` | `Vac_ablation_two_photon\2022-11-11\cmn-tdt-col9a2gfpcaax-col8gfpcaax_2dpf\New folder (2)` | No: other figures |
| `New folder (15)` | `9-10-2024-col8-gfp-caax-3dpf\2024-09-10\New folder (3)` | Yes: `3dpf_9-10-24_cells2_5` |
| `New folder (16)` | `3dpf-gfpcaax-h2a-tdtom\New folder (2)` | Yes: `3dpf_3dpf-gfpcaax-h2a-tdtom_cells51_53` |
| `New folder (17)` | `4-22-2025-cavin1b-cfosmyl121-GFP-3dpf\2025-04-22\New folder (2)` | No: other figures |
| `New folder (18)` | `4dpf\col8(gfpcaax)-cftr-h2a-tdtom\New folder (4)` | Yes: `4dpf_col8_cftr_fish1_cell7` |
| `New folder (19)` | `5-20-2025-4dpf-myosin\2025-05-20\New folder (2)` | Yes: `4dpf_5-20-2025_myo_fish2_cells4_6` |
| `New folder (20)` | `5-20-2025-4dpf-myosin\2025-05-20\New folder (3)` | Yes: `4dpf_5-20-2025_myo_fish3_cell4` |
| `New folder (21)` | `5-20-2025-4dpf-myosin\2025-05-20\New folder (4)` | Yes: `4dpf_5-20-2025_myo_fish4_cells4_6` |
| `New folder (22)` | `9-10-2024-col8-gfp-caax-3dpf\2024-09-10\New folder (3)` (the same `Results.csv` files as `New folder (15)`) | No: the notebook reads `New folder (15)` |
| `New folder (23)` | `9-18-24-col8-gfp-caax-2dpf\2024-09-18\New folder` (the notebook uses its subfolder `New folder (2)`) | Yes: `2dpf_9-18-24_cell29` |
| `New folder (24)` | `cmn-tdtomato-col9gfpcaax-col8a1agfpcaax-4dpf\fine-ablatin-harsh-response-bent-notochord` | Yes: `4dpf_cmn-col9-col8_bent_notochord_cells6_9` |
| `New folder (25)` | `9-19-24-col8-gfp-caax-3dpf\2024-09-19\New folder (4)` | No: other figures |
| `New folder (26)` | `TGKI-cmn-tdtom-col8-gfpcaax-4dpf\2024-12-01\New folder (3)` | Yes: `4dpf_TGKI_cmn-col8_2024-12-01_cells4_5_6` |

### Fig. 5E only, 120–240 hpf: archived in `D:\data_code_for_paper\New folder (10)`
All 20 experiments (102 files) are in the archive, one subfolder per experiment, numbered in the order of the table.

- **The two 5 dpf names are swapped:** `5dpf-…-cells1-2` comes from original `New folder (2)` and is archived in `New folder`. `5dpf-…-cells1-2-2` comes from original `New folder` and is archived in `New folder (2)`.
- **`New folder (3)` (6 dpf fish1)** holds the five CSVs the notebook reads at its top level. The same tables are also saved as `Results.csv` inside the timepoint folders `PreAblationT1` and `PostAblationT1`–`T4`. Either copy can be used.
- **10 dpf, `New folder (14)`–`(16)`:** the `Results-*.csv` files sit directly in the experiment folder. In `(15)` and `(16)` the first file is named `Results-pre.csv` (lower case), which Windows treats as the same name.

| Stage | Experiment (`name`) | Original folder (`D:\ablation\…`) | Archive folder (`D:\data_code_for_paper\…`) | Timepoint subfolders (or files), in time order |
|---|---|---|---|---|
| 5 dpf | `5dpf-tg(cavin1b-mscarlet)-cells1-2` | `5dpf\tg(cavin1b-mscarlet)-cavin1b(hsp701-yfp-lamin\New folder (2)` | `New folder (10)\New folder` | `New folder`, `New folder (2)`, `New folder (3)`, `New folder (4)`, `New folder (5)` |
| 5 dpf | `5dpf-tg(cavin1b-mscarlet)-cells1-2-2` | `5dpf\tg(cavin1b-mscarlet)-cavin1b(hsp701-yfp-lamin\New folder` | `New folder (10)\New folder (2)` | `New folder`, `New folder (2)`, `New folder (3)`, `New folder (4)`, `New folder (5)`, `New folder (6)`, `New folder (7)`, `New folder (8)`, `New folder (9)`, `New folder (10)`, `New folder (11)` |
| 6 dpf | `6dpf_col8a1a_fish1_cells4_5` | `Vac_ablation_two_photon\2022-11-02-col8a1a-gfpCaax-6dpf\volume measurement` | `New folder (10)\New folder (3)` | `PreAblation.csv`, `PostAblationT1.csv`, `PostAblationT2.csv`, `PostAblationT3.csv`, `PostAblationT4.csv` |
| 6 dpf | `6dpf_col8a1a_fish2_cell6` | `Vac_ablation_two_photon\2022-11-02-col8a1a-gfpCaax-6dpf\fish2` | `New folder (10)\New folder (4)` | `PreAblation`, `New-21-PostAblation`, `New-21-PostAblationT2`, `New-22-PostAblationT1`, `New-22-PostAblationT3` |
| 6 dpf | `6dpf_1` | `col8-inX-6dpf-and-dstyk-spzl-inx-2dpf\2025-12-08\col8-6dpf\New folder` | `New folder (10)\New folder (5)` | `New folder`, `New folder (2)`, `New folder (3)`, `New folder (4)`, `New folder (5)` |
| 6 dpf | `6dpf_2` | `col8-inX-6dpf-and-dstyk-spzl-inx-2dpf\2025-12-08\col8-6dpf\New folder (2)` | `New folder (10)\New folder (6)` | `New folder`, `New folder (2)`, `New folder (3)`, `New folder (4)` |
| 6 dpf | `6dpf_3` | `col8-inX-6dpf-and-dstyk-spzl-inx-2dpf\2025-12-08\col8-6dpf\New folder (4)` | `New folder (10)\New folder (7)` | `New folder`, `New folder (2)`, `New folder (3)`, `New folder (4)`, `New folder (5)` |
| 6 dpf | `6dpf_4` | `col8-inX-6dpf-and-dstyk-spzl-inx-2dpf\2025-12-08\col8-6dpf\New folder (6)` | `New folder (10)\New folder (8)` | `New folder`, `New folder (2)`, `New folder (3)`, `New folder (4)` |
| 7 dpf | `7dpf_1` | `col8-inx-7dpf\2025-12-09\New folder (2)` | `New folder (10)\New folder (9)` | `New folder`, `New folder (2)`, `New folder (3)` |
| 7 dpf | `7dpf_2` | `col8-inx-7dpf\2025-12-09\New folder (3)` | `New folder (10)\New folder (10)` | `New folder`, `New folder (2)`, `New folder (3)`, `New folder (4)` |
| 7 dpf | `7dpf_3` | `col8-inx-7dpf\2025-12-09\New folder (4)` | `New folder (10)\New folder (11)` | `New folder`, `New folder (2)`, `New folder (3)`, `New folder (4)`, `New folder (5)`, `New folder (6)` |
| 7 dpf | `7dpf_4` | `col8-inx-7dpf\2025-12-09\New folder (5)` | `New folder (10)\New folder (12)` | `New folder`, `New folder (2)`, `New folder (3)`, `New folder (4)`, `New folder (5)` |
| 7 dpf | `7dpf_5` | `col8-inx-7dpf\2025-12-09\New folder (6)` | `New folder (10)\New folder (13)` | `New folder`, `New folder (2)`, `New folder (3)`, `New folder (4)` |
| 10 dpf | `10dpf_1` | `Vac_ablation_two_photon\cavin_mscarlet_col8_10dpf\2022-12-29\cut1` | `New folder (10)\New folder (14)` | `Results-Pre.csv`, `Results-postT1.csv`, `Results-postT2.csv`, `Results-postT3.csv`, `Results-postT4.csv` |
| 10 dpf | `10dpf_2` | `Vac_ablation_two_photon\cavin_mscarlet_col8_10dpf\2022-12-29\cut2` | `New folder (10)\New folder (15)` | `Results-Pre.csv`, `Results-postT1.csv`, `Results-postT2.csv`, `Results-postT3.csv`, `Results-postT4.csv`, `Results-postT5.csv`, `Results-postT6.csv`, `Results-postT7.csv` |
| 10 dpf | `10dpf_3` | `Vac_ablation_two_photon\cavin_mscarlet_col8_10dpf\2022-12-29\cut3` | `New folder (10)\New folder (16)` | `Results-Pre.csv`, `Results-postT1.csv`, `Results-postT2.csv`, `Results-postT3.csv`, `Results-postT4.csv`, `Results-postT5.csv` |
| 10 dpf | `10dpf_4` | `cavin1b-mscarlet-cavin1b-hsp701-myl121-10dpf\2025-11-25\New folder` | `New folder (10)\New folder (17)` | `New folder`, `New folder (2)`, `New folder (3)`, `New folder (4)`, `New folder (5)` |
| 10 dpf | `10dpf_5` | `cavin1b-mscarlet-cavin1b-hsp701-myl121-10dpf\2025-11-25\New folder (2)` | `New folder (10)\New folder (18)` | `New folder`, `New folder (2)`, `New folder (3)`, `New folder (4)`, `New folder (5)` |
| 10 dpf | `10dpf_6` | `cavin1b-mscarlet-cavin1b-hsp701-myl121-10dpf\2025-11-25\New folder (3)` | `New folder (10)\New folder (19)` | `New folder`, `New folder (2)`, `New folder (3)`, `New folder (4)` |
| 10 dpf | `10dpf_7` | `cavin1b-mscarlet-cavin1b-hsp701-myl121-10dpf\2025-11-25\New folder (4)` | `New folder (10)\New folder (20)` | `New folder`, `New folder (2)`, `New folder (3)` |

### Fig. S3H, 48 hpf: archived in `D:\data_code_for_paper\New folder (6)`
All 8 experiments (37 files) are in the archive.

| Group | Experiment (`name`) | Original folder (`D:\ablation\…`) | Archive folder (`D:\data_code_for_paper\…`) | Timepoint subfolders (or files), in time order |
|---|---|---|---|---|
| 2dpf | `cont 1` | `cavin1b-mscarlet-cavin1b-hsp701-myl121-bungalow toxin-500uM-CytoD1mM-2dpf\control-heart-injection-myosin-cavin-2dpf-10%DMSO\2026-01-02\New folder` | `New folder (6)\Control_injection\New folder` | `New folder`, `New folder (2)`, `New folder (3)`, `New folder (4)`, `New folder (5)` |
| 2dpf | `cont 2` | `cavin1b-mscarlet-cavin1b-hsp701-myl121-bungalow toxin-500uM-CytoD1mM-2dpf\control-heart-injection-myosin-cavin-2dpf-10%DMSO\2026-01-02\New folder (2)` | `New folder (6)\Control_injection\New folder (2)` | `New folder`, `New folder (2)`, `New folder (3)`, `New folder (4)`, `New folder (5)` |
| 2dpf | `cont 3` | `cavin1b-mscarlet-cavin1b-hsp701-myl121-bungalow toxin-500uM-CytoD1mM-2dpf\control-heart-injection-myosin-cavin-2dpf-10%DMSO\2026-01-02\New folder (3)` | `New folder (6)\Control_injection\New folder (3)` | `New folder`, `New folder (2)`, `New folder (3)`, `New folder (4)`, `New folder (5)` |
| 2dpf | `cont 4` | `cavin1b-mscarlet-cavin1b-hsp701-myl121-bungalow toxin-500uM-CytoD1mM-2dpf\control-heart-injection-myosin-cavin-2dpf-10%DMSO\2026-01-02\New folder (4)` | `New folder (6)\Control_injection\New folder (4)` | `New folder`, `New folder (2)`, `New folder (3)`, `New folder (4)`, `New folder (5)` |
| 2dpf-cytoD | `2dpf_cytoD_1` | `cavin1b-mscarlet-cavin1b-hsp701-myl121-bungalow toxin-500uM-CytoD1mM-2dpf\2025-12-18\New folder (3)` | `New folder (6)\CytoD_injection\New folder (3)` | `New folder`, `New folder (2)`, `New folder (3)`, `New folder (4)` |
| 2dpf-cytoD | `2dpf_cytoD_2` | `cavin1b-mscarlet-cavin1b-hsp701-myl121-bungalow toxin-500uM-CytoD1mM-2dpf\2025-12-18\New folder (4)` | `New folder (6)\CytoD_injection\New folder (4)` | `New folder`, `New folder (2)`, `New folder (3)`, `New folder (4)` |
| 2dpf-cytoD | `2dpf_cytoD_3` | `cavin1b-mscarlet-cavin1b-hsp701-myl121-bungalow toxin-500uM-CytoD1mM-2dpf\2025-12-18\New folder (5)` | `New folder (6)\CytoD_injection\New folder (5)` | `New folder`, `New folder (2)`, `New folder (3)`, `New folder (4)`, `New folder (5)` |
| 2dpf-cytoD | `2dpf_cytoD_4` | `cavin1b-mscarlet-cavin1b-hsp701-myl121-bungalow toxin-500uM-CytoD1mM-2dpf\2025-12-18\New folder (6)` | `New folder (6)\CytoD_injection\New folder (6)` | `New folder`, `New folder (2)`, `New folder (3)`, `New folder (4)` |

Cell 4 also loads a fifth CytoD experiment, `…\2025-12-18\New folder (7)`. It is not in `exp_groups` and is not plotted. Its copy is in `New folder (6)\CytoD_injection\New folder (7)`.


### Experiment definitions (cells 7 and 8)
Each experiment is one dictionary with:
- `name`
- `paths`: the loaded `Results.csv` tables, in time order
- `times`
- `cells`: `{label: row index}`. The **row index in `Results.csv` of each punctured cell** that is analysed. Cells are tracked by row order across timepoints.

**Cell 8, `exp_by_dpf`:** used by cells 8 and 12.

| Stage | Experiments | Punctured cells |
|---|---|---|
| 2 dpf (48 hpf) | 6 | 12 |
| 3 dpf (72 hpf) | 7 | 13 |
| 4 dpf (96 hpf) | 6 | 11 |
| 5 dpf (120 hpf) | 2 | 4 |
| 6 dpf (144 hpf) | 6 | 8 |
| 7 dpf (168 hpf) | 5 | 10 |
| 10 dpf (240 hpf) | 7 | 14 |

**Cell 7, `exp_groups`:** used for S3H.
- `"2dpf"`: labelled Control. 4 DMSO-injected experiments, 8 cells.
- `"2dpf-cytoD"`: labelled CytoD. 4 experiments, 8 cells.

`EXCLUDE_FROM_VIOLIN = {"vac-frag"}` in cell 7 refers to a vacuole-fragmentation group that has since been removed from the notebook. It has no effect now, but it still sets the output file name (`…_excluded_vac-frag`).

## Parameters
| Parameter | Value | Cell | Meaning |
|---|---|---|---|
| `TIME_WINDOW_MIN` | 20 min | 7, 8 | Post-ablation window for the violin plots |
| `mode` / `MODE` | `"last"` (cell 8), `"clamp"` with `T_EVAL = 20` (cell 7) | 7, 8 | Value taken from each trace: its last measurement within 0–20 min. "clamp" interpolates at min(20 min, last time), which is the same thing for these data |
| `TIME_WINDOW_MIN` | 100 min | 12 | Traces are kept up to 100 min |
| `N_POINTS_GRID` | 80 | 12 | Grid points for the pooled mean curve (0–100 min) |
| `T_FIT_MAX` | 80 min | 12 | Fit window. The vertical dotted line in Fig. 3M marks it |
| `MIN_COUNTS_FOR_FIT` | 5 | 12 | Only grid points with at least 5 contributing traces are used in the fit |
| `MIN_POINTS_FOR_TRACE` | 2 | 12 | Fewest timepoints a trace needs |

## Method
1. **Per-cell trace.**
   - A t = 0 point is inserted with the volume of the last pre-ablation frame.
   - ΔV(t) = (V(t) − V(0)) / V(0) × 100.
   - Only t ≥ 0 is kept.
2. **Fig. 3M (cell 12):**
   1. **Pooling.** All 36 punctured cells at 2, 3 and 4 dpf are pooled.
   2. **Mean curve.** Each trace is linearly interpolated onto a common 0–100 min grid, within its own time range only. The thick line is the mean and the band is ± s.d. at each grid point. Thin lines are the individual traces.
   3. **Fits.** Two models are fitted to the pooled mean on a 60-point grid from 0 to 80 min, using only points with ≥ 5 traces. Points are weighted by the s.e.m. (`curve_fit`, `sigma = s.e.m.`, `absolute_sigma=True`).
      - single exponential: A·(1 − e^(−t/τ))
      - bi-exponential: A₁·(1 − e^(−t/τ₁)) + A₂·(1 − e^(−t/τ₂))
   4. **Result** (printed by cell 12):
      - **Bi-exponential:** A₁ = −18.5 ± 3.7 %, τ₁ = 2.4 ± 0.7 min; A₂ = −45.6 ± 2.8 %, τ₂ = 30.8 ± 7.5 min. R² = 0.995, AIC = −7.6.
      - **Single exponential:** A = −54.5 %, τ = 11.9 min. R² = 0.913, AIC = 156.8.
   5. **Diagnostics.** The cell also prints sampling diagnostics: the first post-ablation interval of each trace, and how many traces cover the fast and slow phases.
3. **Fig. 5E (cell 8):**
   - Each punctured cell's last ΔV within 0–20 min, grouped by stage.
   - Violin plot with individual cells (jittered) and the median and IQR.
4. **Fig. S3H (cell 7):**
   - Same per-cell value as cell 8, for Control (DMSO) and CytoD.
   - Statistics (printed, not on the plot):
     - Welch t-test p = 0.027
     - Mann–Whitney p = 0.083 (Holm-adjusted p = 0.083)
     - permutation test on the median difference (10,000 permutations, seed 0), p = 0.025; Δmedian = −20.0 %
     - Cliff's δ = −0.53
   - Medians: Control −43.2 %, CytoD −23.3 %.

## Outputs
- **Figures:** the files listed in the panel table, written to the current folder (`Fig4/`).
- **No CSV of plotted values is saved.**
  - The per-cell values can be rebuilt from the `Results.csv` files and row indices given in cells 1, 3–5, 7 and 8.
  - Cell 7 prints the S3H per-cell summary.
  - Cell 12 prints the fit parameters.

## Upstream / downstream
- **Upstream:** Fiji + LimeSeg, which produce the per-timepoint `Results.csv` of every ablation experiment.
- **Downstream:** none.

## Dependencies
Python 3.12.12 (conda environment `o3d`); `numpy`, `pandas`, `scipy` (`curve_fit`, statistical tests), `matplotlib`.

## How to run
Run the data cells first, then the plotting cell you need:
- **Fig. 3M:** cells 1, 3, 8, then 12. Cell 12 uses `exp_by_dpf`, which is defined in cell 8.
- **Fig. 5E:** cells 1, 3, then 8.
- **Fig. S3H:** cells 4, 5, then 7.
