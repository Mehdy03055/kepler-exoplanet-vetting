# CONTRIBUTIONS - ownership matrix

One module per student. The owner wrote or reviewed every line of the module, can explain every function,
hyperparameter and library call in it at the oral defense, and authors at least one entry in
`PROMPT_LOG.md` and one in `AI_AUDIT.md` before the final submission.

| Module | Owner | Scope | Files / functions (to date) | Reviewer |
|---|---|---|---|---|
| M1 - Data collection, audit, evaluation protocol | Mohamed Diawara | Snapshots, consistency and provenance checks, column audit, split design, metrics | `01_week1_dataset_inspection.ipynb`: `load_snapshots`, `check_consistency`, `label_counts`, `label_transitions`, `missingness`, `provenance`; `02_week2_preparation_baseline.ipynb`: `load_and_merge`, `audit_columns`, `split_by_star`, leak measurements (a)-(c) | Raphael Delavictoire |
| M2 - Preprocessing, features, baseline | Dorian Courcelle | Imputation, scaling, engineered physical features, pipeline, baseline and trivial references, exploratory analysis | `02_week2_preparation_baseline.ipynb`: `engineer`, `feature_family`, `make`, `cv_eval`, EDA figures w2_01 to w2_05, baselines | Mohamed Diawara |
| M3 - Models, selection, tuning | Marc Chen | Follow-up leak analysis (week 2); planned: model families, ensembles, feature selection, hyperparameter search | `02_week2_preparation_baseline.ipynb`: `probe`, section 8 (d), figure w2_06 | Dorian Courcelle |
| M4 - Final evaluation, interpretation, interface | Raphael Delavictoire | Provenance and reproducibility (weeks 1-2); planned: evaluation on the held-out test stars, interpretation, error analysis, time-travel validation, 3D interface (objective 5) | `README.md`, `requirements.txt`, re-execution check of the notebooks | Marc Chen |

## Week-by-week log

| Week | Member | Contribution |
|---|---|---|
| 1 | Mohamed Diawara | Topic and dataset choice; week 1 inspection notebook; specification report; PROMPT_LOG P1, P2; AI_AUDIT A3 |
| 1 | Dorian Courcelle | Review of the consistency check between the two snapshots and of the data section of the specification; PROMPT_LOG P3 (column audit); AI_AUDIT A2 |
| 1 | Marc Chen | Choice of the primary metric and of the split by star for the specification; PROMPT_LOG P4 |
| 1 | Raphael Delavictoire | Provenance of the two files (sources, checksums, vetting date); PROMPT_LOG P5; AI_AUDIT A1 |
| 2 | Mohamed Diawara | Column audit and exclusion list (`audit_columns`); test stars set aside before the EDA (`split_by_star`); measurement of leaks (a) target, (b) group, (c) selection |
| 2 | Dorian Courcelle | Feature engineering (11 physical ratios, 15 log transforms); preprocessing pipeline; exploratory analysis on development stars; baseline and trivial references |
| 2 | Marc Chen | Follow-up leak (d): diagnosis of the one-rule baseline, probe experiment, removal of 31 columns; PROMPT_LOG P6; AI_AUDIT A4 |
| 2 | Raphael Delavictoire | Week 2 report (LaTeX); README and pinned requirements; full re-execution of both notebooks to check reproducibility |

## Requirement tracker (final submission)

| Member | PROMPT_LOG entry | AI_AUDIT entry |
|---|---|---|
| Mohamed Diawara | P1, P2 | A3 |
| Dorian Courcelle | P3 (to run) | A2 |
| Marc Chen | P4 (to run), P6 (to run) | A4 |
| Raphael Delavictoire | P5 (to run) | A1 |
