# Beyond Discrimination: Threshold Selection Uncertainty, Transportability and Adaptation in Clinical Tabular AI

Code and outputs for the manuscript BSPC-D-26-12378 (under review at *Biomedical Signal Processing and Control*), which introduces the Trustworthy Tabular AI Evaluation Framework (TTAF).

The study develops Random Forest (RF), TabTransformer (TT) and logistic regression (LR) models on a gestational diabetes mellitus (GDM) dataset. It then examines how their decision thresholds behave when transported to the PIMA Indians Diabetes Database, which is used as an external methodological proxy and not as a GDM validation cohort. It also asks how uncertain the source threshold is in the first place, and whether a reference-anchored Threshold-Instability Score, TS_ref(τ; τ₀), can recover the intended operating behaviour without retraining.

## Repository contents

| Path | What it is |
| --- | --- |
| `TTAF_AC_Fixed_v8_complete.ipynb` | The single analysis notebook. It produces every number, table and figure in the manuscript and supplementary material. |
| `requirements.txt` | Packages needed to run the notebook, with the analysis packages pinned to the official run. |
| `v8_outputs/requirements_v8.txt` | The package list the notebook wrote during the official run, kept as a record. |
| `v8_outputs/run_environment_v8.json` | Python version, platform and library versions recorded at run time. |
| `v8_outputs/models/` | Saved models (`RF_v8.joblib`, `TT_v8.pt` with `TT_v8.joblib`, `LR_v8.joblib`) and their predictions on the calibration, test and PIMA partitions (`*_v8_predictions.csv`). |
| `v8_outputs/tables/` | All result tables from Sections 1 to 22 of the notebook, as CSV files. |
| `v8_outputs/tables_extended_grid/` | Extended-grid sensitivity results from Section 23 (manuscript Table S10 and Figure S8). |
| `v8_outputs/figures/` | All figures from Sections 1 to 22. |

## Data

The two datasets are publicly available and are not redistributed here.

* GDM development dataset (n = 3,525): https://www.kaggle.com/datasets/sumathisanthosh/gestational-diabetes-mellitus-gdm-dataset. Save it as `GestationalDiabeticDataSet.xlsx`.
* PIMA Indians Diabetes Database (n = 768): https://www.kaggle.com/datasets/uciml/pima-indians-diabetes-database. Save it as `diabetes.csv`.

Place both files in the same folder as the notebook, or in a `data/` subfolder.

## How to reproduce the results

1. Create a Python 3.10 environment and install the pinned packages:
   ```
   pip install -r requirements.txt
   ```
   On Linux, pip installs a GPU build of PyTorch by default. To match the official CPU-only run, install PyTorch first with `pip install torch==2.9.0 --index-url https://download.pytorch.org/whl/cpu` and then run the command above.
2. Open `TTAF_AC_Fixed_v8_complete.ipynb` and choose **Restart Kernel and Run All**. A full run takes roughly 10 to 20 minutes on a laptop CPU, plus a few minutes for Section 23. All outputs are written to `v8_outputs/`.
3. Check the two reproducibility checkpoints:
   * **Section 5 (Table S11 in the notebook, manuscript Table S6)** reloads each saved model, confirms that it reproduces its predictions exactly, and prints a SHA-256 fingerprint of the predictions.
   * **Section 23.1** checks the saved predictions against the same fingerprints before the extended-grid analysis.

The official run gives these fingerprints:

| Model | Fingerprint |
| --- | --- |
| Random Forest | `a77376773dff3d04` |
| TabTransformer | `980a27d6843ec0d4` |
| Logistic regression | `e3f39854d8ef066b` |

If all three print **MATCH**, your run reproduces the published numbers exactly. A different operating system or library version can change the duplicate-controlled partitions slightly. The fingerprints will then differ, and the numbers will be close to the published ones but not identical.

## Notebook structure

Sections 1 to 22 cover the full analysis:

* setup and data loading;
* the duplicate audit and duplicate-controlled stratified group partitions;
* model training, the saved checkpoints and the prediction fingerprints;
* source-threshold selection on the calibration partition;
* transport to PIMA;
* threshold adaptation under four strategies;
* held-out target splits;
* common-utility net benefit;
* glucose-exclusion and glucose-only models;
* the weight-sensitivity and labelled-sample analyses;
* explainability, subgroups and the complete-case analysis;
* source-threshold uncertainty (Table S8).

Section 23 repeats the threshold search on an extended grid down to 0.0001. It does this because the TS-minimised thresholds of TT and LR fell on the 0.01 floor of the original grid. This section reuses the predictions saved in Section 5 and retrains nothing.

## Where each manuscript table comes from

The notebook names some output files by their working order, and the supplementary tables were renumbered in the manuscript. This mapping links the two.

| Manuscript | Output file(s) |
| --- | --- |
| Table 1B | `tables/table1B_characteristics.csv`, `tables/table1B_psi.csv` |
| Table 2 | `tables/table2_weight_sensitivity_tau_star.csv` |
| Table 3 | `tables/table3_calibration_sweep.csv` |
| Table 4 | `tables/table4_repeated_seed_summary.csv`, `tables/table4_repeated_seed_all.csv` |
| Tables 5 to 12 | `tables/table5_*.csv` to `tables/table12_*.csv` (same numbers) |
| Tables 13A to 13C | `tables/table13AB_shap_stability.csv`, `tables/table13C_shap_lime_global.csv`, `tables/table13D_shap_lime_summary.csv` |
| Tables 14 to 16 | `tables/table14_subgroup_age.csv`, `tables/table15_subgroup_bmi.csv`, `tables/table16_subgroup_parity.csv` |
| Table S1 | `tables/tableS1_adaptation_all_strategies.csv` |
| Table S2 | `tables/tableS2_S4_winning_strategy.csv`, `tables/tableS2_rescored_candidates.csv` |
| Table S3 | `tables/tableS5_split_validation_summary.csv`, `tables/tableS5_optimism.csv` |
| Table S4 | `tables/tableS6_no_glucose_split_validation.csv` |
| Table S5 | `tables/tableS9A_duplicate_audit.csv`, `tables/tableS9B_partitions.csv` |
| Table S6 | `tables/tableS12_frozen_reference.csv`, `tables/tableS11_checkpoints_fingerprints.csv` |
| Table S7 | `tables/tableS7A_missingness.csv`, `tables/tableS7_missingness_sensitivity.csv` |
| Table S8 | `tables/tableS8A_threshold_source.csv`, `tables/tableS8B_calibration_draws_summary.csv` |
| Table S9 | `tables/tableS10A_common_utility_full.csv`, `tables/tableS10C_common_utility_paired.csv` |
| Table S10A | `tables_extended_grid/tableS13A_fine_grid_full_cohort.csv` |
| Table S10B | `tables_extended_grid/tableS13B_fine_grid_heldout_summary.csv`, `tables_extended_grid/tableS13D_fine_grid_bootstrap_summary.csv` |
| Table S10C | `tables_extended_grid/tableS13C_fine_grid_common_utility_paired.csv` |
| Table S10D | `tables_extended_grid/tableS13F_fine_grid_weights.csv` |
| Table S10E | `tables_extended_grid/tableS13E_fine_grid_sample_size.csv` |

The main figures keep their numbers in `v8_outputs/figures/`; Figure 1 is a schematic of the framework. The supplementary figures map as follows: S1 `figS5_strategy_metric_heatmap.png`, S2 `figS6_strategy_radar.png`, S3 `figS3_before_after_specificity.png`, S4 `figS4_before_after_net_benefit.png`, S5 `figS7_tau0_bootstrap_distribution.png`, S6 `figS8_common_utility_net_benefit.png`, S7 `fig07C_lr_probability_distributions.png` and S8 `tables_extended_grid/figS8_fine_grid_ts.png`.

## Important caveats

PIMA records a general (type 2) diabetes outcome and is not a GDM cohort. The external results are evidence about threshold behaviour under distribution shift, not about clinical performance in GDM screening. The development data have outcome-dependent missingness and undisclosed provenance, and the timing of glucose measurement relative to diagnosis cannot be verified. See Sections 2.1, 2.3 and 4.7 of the manuscript.

## Citation

If you use this code, please cite the article once it is published. Until then, cite this repository and the release tag used.
