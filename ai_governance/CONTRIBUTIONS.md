# CONTRIBUTIONS - ownership matrix

One module per student. The owner wrote or reviewed every line of the module, can explain every function,
hyperparameter and library call in it at the oral defense, and authors at least one entry in
`PROMPT_LOG.md` and one in `AI_AUDIT.md` before the final submission.

| Module | Owner | Scope | Files / functions  | Reviewer |
|---|---|---|---|---|
| M1 - Data collection, audit, evaluation protocol | Mohamed Diawara | Snapshots, consistency and provenance checks, column audit, split design, metrics | `01_week1_dataset_inspection.ipynb`: `load_snapshots`, `check_consistency`, `label_counts`, `label_transitions`, `missingness`, `provenance`; `02_week2_preparation_baseline.ipynb`: `load_and_merge`, `audit_columns`, `split_by_star`, leak measurements (a)-(c); `03_week3_models_experiments.ipynb`: `signal_only`, `fold_fit` fix; `04_week4_final_evaluation.ipynb`: robustness checks (section 5) | Raphael Delavictoire |
| M2 - Preprocessing, features, baseline | Dorian Courcelle | Imputation, scaling, engineered physical features, pipeline, baseline and trivial references, exploratory analysis | `02_week2_preparation_baseline.ipynb`: `engineer`, `feature_family`, `make`, `cv_eval`, EDA figures w2_01 to w2_05, baselines; `03_week3_models_experiments.ipynb`: ablation, `fs_pipe`, `selected`; `04_week4_final_evaluation.ipynb`: SHAP, permutation importance, error slices, label noise (section 3) | Mohamed Diawara |
| M3 - Models, selection, tuning | Marc Chen | Follow-up leak analysis (week 2); model families, feature selection, stability selection, hyperparameter search (week 3) | `02_week2_preparation_baseline.ipynb`: `probe`, section 8 (d); `03_week3_models_experiments.ipynb`: model comparison, `stability_select`, randomised and nested search, learning curve | Dorian Courcelle |
| M4 - Final evaluation, interpretation, interface | Raphael Delavictoire | Provenance and reproducibility (weeks 1-3); evaluation on the held-out test stars, calibration and threshold, time-travel validation, 3D interface (week 4) | `README.md`, `requirements.txt`; `04_week4_final_evaluation.ipynb`: `metrics`, `star_bootstrap`, `paired`, calibration, time travel (sections 2, 4), `build_interface`; `interface/` | Marc Chen |

## Week-by-week log

| Week | Member | Contribution |
|---|---|---|
| 1 | Mohamed Diawara | Topic and dataset choice; week 1 inspection notebook; specification report; PROMPT_LOG P1 (dataset search); AI_AUDIT A3 |
| 1 | Dorian Courcelle | Review of the consistency check between the two snapshots and of the data section of the specification; PROMPT_LOG P3 (column audit); AI_AUDIT A2 |
| 1 | Marc Chen | Choice of the primary metric and of the split by star for the specification; PROMPT_LOG P4 |
| 1 | Raphael Delavictoire | Provenance of the two files (sources, checksums, vetting date); PROMPT_LOG P2 (dataset verification), P5; AI_AUDIT A1 |
| 2 | Mohamed Diawara | Column audit and exclusion list (`audit_columns`); test stars set aside before the EDA (`split_by_star`); measurement of leaks (a) target, (b) group, (c) selection |
| 2 | Dorian Courcelle | Feature engineering (11 physical ratios, 15 log transforms); preprocessing pipeline; exploratory analysis on development stars; baseline and trivial references |
| 2 | Marc Chen | Follow-up leak (d): diagnosis of the one-rule baseline, probe experiment, removal of 31 columns; PROMPT_LOG P6; AI_AUDIT A4 |
| 2 | Raphael Delavictoire | Week 2 report (LaTeX); README and pinned requirements; full re-execution of both notebooks to check reproducibility |
| 3 | Mohamed Diawara | Review of every `fit` outside a pipeline in the week 3 code and fix with `fold_fit` (AI_AUDIT A8); week 3 data rebuild (`signal_only`) |
| 3 | Dorian Courcelle | Ablation by feature family; filter / wrapper / embedded selection with noise probes (`fs_pipe`, `selected`); experiment on why the filter fails (AI_AUDIT A6) |
| 3 | Marc Chen | Comparison of eight model families; stability selection with nested evaluation (AI_AUDIT A7); randomised search, nested tuning estimate, learning curve; choice of the final model and challengers |
| 3 | Raphael Delavictoire | Week 3 report (LaTeX); consistency review of the weekly reports (AI_AUDIT A5); re-execution of the three notebooks |
| 4 | Mohamed Diawara | Seven robustness checks (adversarial validation, duplicates, missing values, stellar-derived features, covariate shift, siblings and multiplicity, 2017 columns only); final report (LaTeX) |
| 4 | Dorian Courcelle | Interpretation: SHAP values and permutation importance; error analysis by slice; label-noise analysis on the 2017 false positives |
| 4 | Marc Chen | Export of the interface data (honest out-of-fold scores, SHAP drivers); 3D interface (`interface/template.html`) and its demonstration at the oral; review of the M4 code |
| 4 | Raphael Delavictoire | Single evaluation on the test stars with star bootstrap and paired comparisons; calibration and 99 %-precision threshold; time-travel validation; AI_AUDIT A9 |

## Requirement tracker (final submission)

| Member | PROMPT_LOG entry | AI_AUDIT entry |
|---|---|---|
| Mohamed Diawara | P1 | A3, A8 |
| Dorian Courcelle | P3 | A2, A6 |
| Marc Chen | P4, P6 | A4, A7 |
| Raphael Delavictoire | P2, P5 | A1, A5, A9 |
