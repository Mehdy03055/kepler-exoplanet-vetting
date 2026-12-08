# PROMPT_LOG - AI-use disclosure and high-stakes prompts

## 0. Disclosure

| Item | Tool | Use |
|---|---|---|
| Dataset search and verification | LLM assistant | Candidate datasets proposed after P1, checked with P2; choice made by the team |
| Week 1 inspection notebook | LLM assistant | Code drafted by AI; reviewed and executed by M1 owner |
| Week 1 specification | LLM assistant | LaTeX prose drafted by AI; edited by the team; flaws logged in `AI_AUDIT.md` |
| Week 2 notebook (`02_week2_preparation_baseline.ipynb`) | LLM assistant | Code drafted by AI; reviewed and executed by the M1 and M2 owners; leak (d) diagnosed with P6 |
| Week 2 report | LLM assistant | LaTeX prose drafted by AI; edited by the team; flaws logged in `AI_AUDIT.md` |
| Week 3 notebook (`03_week3_models_experiments.ipynb`) | LLM assistant | Code drafted by AI; reviewed and executed by the M3 owner; leaks found in review logged as A7, A8 |
| Week 3 report | LLM assistant | LaTeX prose drafted by AI; edited by the team; flaws logged in `AI_AUDIT.md` (A5, A6) |
| Week 4 notebook (`04_week4_final_evaluation.ipynb`) | LLM assistant | Code drafted by AI; reviewed and executed by the M4 owner; flaw found in review logged as A9 |
| 3D interface (`interface/template.html`) | LLM assistant | HTML / JavaScript drafted by AI; data, scores and wording checked by the team against the notebook |
| Final report (`report/Report_Group_Diawara_Courcelle_Chen_Delavictoire.pdf`) | LLM assistant | LaTeX prose drafted by AI; edited by the team; flaws logged in `AI_AUDIT.md` |

AI output is treated as a draft. Every statistical claim in the report is re-computed by a notebook cell; every
flaw found in an AI output is logged in `AI_AUDIT.md`. Trivial lookups (syntax, LaTeX errors) are not logged.

Entry format: date, author, tool, decision at stake, prompt (verbatim), what it constrained, what the AI
returned, what we verified, decision taken.

---

## P1 - Dataset search (constrained) - owner: Mohamed Diawara
- **Run on:** 2026-12-08 - **Owner:** Mohamed Diawara - **Tool:** LLM assistant
- **Decision at stake:** which dataset the project is built on.
- **Prompt:**
  > Supervised ML project, Data & AI master, 4 weeks, group of 4. Theme: astronomy / space. Constraints: public and real data (not simulated), tabular, 5,000 to 100,000 rows, a clear target, open licence, citable source (DOI or agency). Propose 5 datasets. For each: exact source, size, target, class imbalance, known risks (leakage, noisy labels), and why it is or is not suitable. Do not cite any dataset you are not sure exists; state your level of certainty.
- **What it constrained:** real data only, theme, size, target, licence, citable source, known risks, a rule against invented datasets. Without these criteria a first, unconstrained request had produced C-MAPSS, simulated and off-theme (`AI_AUDIT.md` A3).
- **AI answer (summary):**
  - Kepler Objects of Interest, cumulative table (NASA Exoplanet Archive, DOI 10.26133/NEA4): about 9,600 signals, about 140 columns, target CONFIRMED / FALSE POSITIVE / CANDIDATE, roughly 30 % confirmed among decided objects. Risks: vetting columns contain the verdict, several signals per star, labels revised over time. Suitable; high certainty.
  - TESS Objects of Interest (ExoFOP / NASA archive): about 7,000 rows, follow-up disposition; most objects still undecided, few labels. Partly suitable; high certainty on existence, medium on label counts.
  - HTRU2 pulsar candidates (UCI repository): 17,898 rows, 8 features, 9 % pulsars. Clean and citable but small feature set and an easy task. Suitable as a fallback; high certainty.
  - SDSS DR17 stellar classification (galaxy / star / quasar, 100,000 rows, Kaggle copy of SDSS data). Real and large, but the task is nearly solved by redshift alone. Weak choice; high certainty.
  - Galaxy Zoo morphology tables: labels are crowd vote fractions, so the target is soft and noisy; much larger than the limit. Not suitable as is; medium certainty on sizes.
  - Recommendation: the Kepler KOI table, because it is real, citable, of the right size, and its leakage and label-revision risks make a rich methodological project.
- **What we verified:** the table exists with a DOI; our copies have 9,564 rows; the week 1 notebook loads them and reports labels and missing values.
- **Decision:** Kepler KOI cumulative table, binary task CONFIRMED vs FALSE POSITIVE, CANDIDATE kept apart.

## P2 - Verification of the chosen dataset (constrained) - owner: Raphael Delavictoire
- **Run on:** 2026-12-08 - **Owner:** Raphael Delavictoire - **Tool:** LLM assistant
- **Decision at stake:** whether the data are fit for modelling, before any preprocessing.
- **Prompt:**
  > I chose NASA's KOI cumulative table (9,564 rows, 140 columns, target koi_disposition: CONFIRMED / FALSE POSITIVE / CANDIDATE). Before any modelling, give me the pandas code for: shape and types, target distribution, missing values per column, number of distinct stars (kepid) and of signals per star, and any dated column. Do no preprocessing and no model. For each output, say what it implies for the rest of the project.
- **What it constrained:** inspection only, no preprocessing or model; an implication required for each output.
- **AI answer (summary):**
  - Code: `df.shape`, `df.dtypes.value_counts()`, `df.koi_disposition.value_counts(normalize=True)`, `df.isna().mean().sort_values()`, `df.kepid.nunique()` and `df.groupby("kepid").size().value_counts()`, and a search for columns whose name contains `date` with their distinct values.
  - Implications: CANDIDATE is not a label, so either drop it or keep it as a separate test set; class imbalance requires stratified splits and a metric other than accuracy; columns that are entirely or mostly empty must be listed and justified, not silently imputed; several signals per star require a split by star; any date column must be checked before claiming when the labels were assigned.
- **What we verified:** week 1 notebook: 9,564 rows, 8,214 stars, up to 7 signals per star; T0 has no date column and every T1 row has `koi_vet_date` = 2018-08-16, which led to `AI_AUDIT.md` A1.
- **Decision:** binary task on decided objects, split by star, provenance of both files to be documented.

## P3 - Column audit for leakage (constrained) - owner: Dorian Courcelle
- **Run on:** 2026-12-04 - **Owner:** Dorian Courcelle - **Tool:** LLM assistant
- **Decision at stake:** which columns may be used as model inputs.
- **Prompt:**
  > Here is the list of the 140 columns: [list]. Classify each one: measurement available before the verdict / output of NASA's vetting / identifier / metadata / position. When in doubt, classify it as a verdict and explain why. Then list two indirect leaks that a column-by-column check would miss, with an experiment to detect each one.
- **What it constrained:** the full schema, five classes, a conservative fallback rule, and indirect leaks with a test for each.
- **AI answer (summary):**
  - (a) measurements: transit fit (period, epoch, duration, depth, ror, impact, incl, sma, dor, prad, teq, insol and their errors), signal statistics (SNR, single/multiple event statistics, number of transits, chi-square), centroid offsets (`koi_fwm_*`, `koi_dicco_*`, `koi_dikco_*`), stellar parameters and errors, limb-darkening coefficients, magnitudes, `koi_count`, `koi_tce_plnt_num`.
  - (b) vetting outputs: `koi_disposition`, `koi_pdisposition`, `koi_score`, `koi_fpflag_nt/ss/co/ec`, `koi_comment`, `koi_vet_stat`, `koi_vet_date`, `koi_disp_prov`.
  - (c) identifiers: `rowid`, `kepid`, `kepoi_name`, `kepler_name`, `koi_datalink_dvr/dvs`. Warning: `kepler_name` is given only to confirmed planets, so it is the label in disguise.
  - (d) provenance: `koi_tce_delivname`, `koi_parm_prov`, `koi_sparprov`, `koi_fittype`, `koi_limbdark_mod`, `koi_trans_mod`, `koi_quarters`. (e) sky position: `ra`, `dec`.
  - Indirect routes a column check misses: several KOIs of the same star on both sides of the split (test: compare CV by row and by star); measurements refined after the object looked interesting, for example stellar parameters updated by follow-up observations (test: check whether a trivial model on those columns does suspiciously well); missing-value patterns produced by how rejected objects were processed (test: score with and without missing indicators); preprocessing fitted before the split.
- **What we verified:** the (b) and (c) lists match the exclusion list applied in `02_week2_preparation_baseline.ipynb` (`audit_columns`); `kepler_name` alone gives 100 % accuracy on the development set; CV by row vs by star measured (leak (b)); the follow-up route was confirmed in week 2 (`AI_AUDIT.md` A4).
- **Decision:** exclude identifiers, vetting outputs, provenance, sky position, `koi_time0` (duplicate of `koi_time0bk`) and fully missing columns: 95 raw measurement features kept.

## P4 - Metric and split design (constrained) - owner: Marc Chen
- **Run on:** 2026-12-04 - **Owner:** Marc Chen - **Tool:** LLM assistant
- **Decision at stake:** primary metric and validation scheme.
- **Prompt:**
  > 7,316 labelled rows, 31 % positives, 6,455 stars, up to 6 signals per star. Announcing a false positive is costly. Compare accuracy, PR-AUC, ROC-AUC, F1 and Brier for this case and recommend a primary metric. Propose a train/test split and a cross-validation that prevent the same star from being on both sides, with the scikit-learn classes. List the steps that must be learnt inside each fold.
- **What it constrained:** class balance, grouping, cost asymmetry, leakage of preprocessing, uncertainty.
- **AI answer (summary):**
  - Primary metric PR-AUC: it focuses on the positive class and on ranking, which is the use case; accuracy is misleading (69 % by always answering "false positive"); ROC-AUC is useful but optimistic when many negatives are easy; F1 depends on a threshold; Brier score measures calibration, to report next to PR-AUC.
  - Split: hold out about 20 % of the stars with `StratifiedGroupKFold` (groups = `kepid`), then 5-fold `StratifiedGroupKFold` on the rest.
  - Fit inside the folds: imputation, scaling, feature selection, resampling if any, hyperparameter search (nested), calibration. Fitting them before the split leaks statistics of the validation rows.
  - Uncertainty: bootstrap the test set by star (resample whole stars), not by row. Assumption: stars are independent; check the number of KOIs per star.
- **What we verified:** positive rate 31.3 %, 7,316 labelled KOIs on 6,455 stars, recomputed in the week 2 notebook; development and test positive rates 0.313 / 0.314 after the split; no star on both sides (assert).
- **Decision:** PR-AUC primary, ROC-AUC, F1, precision and recall secondary, accuracy reported but never used to choose; 20 % of stars held out; 5-fold `StratifiedGroupKFold`; all preprocessing inside a `Pipeline`; bootstrap by star planned for the final test score.

## P5 - Validity of the time-travel test (constrained) - owner: Raphael Delavictoire
- **Run on:** 2026-12-04 - **Owner:** Raphael Delavictoire - **Tool:** LLM assistant
- **Decision at stake:** whether the later snapshot can serve as a test of the model trained on the earlier labels.
- **Prompt:**
  > Two snapshots of NASA's KOI cumulative table describe the same 9,564 objects. T0 (Kaggle release, no date column in the file) gives the training labels. T1 (third-party GitHub copy committed 2026-07-07, koi_vet_date = 2018-08-16 for every row, download date unknown) gives later labels. Of the 2,248 T0 candidates, 442 are CONFIRMED and 148 FALSE POSITIVE in T1. We plan to train on T0 labels and evaluate on these 590.
  > 1) List every reason this evaluation could be biased or invalid (for example: how confirmations are decided, information shared between the features and the later decision, unknown dates, columns that exist only in T1).
  > 2) For each, give a concrete check we can run on these two files, or say that it cannot be checked with them.
  > 3) What must we record about the data source so that the result is reproducible?
  > Do not assume facts about NASA's procedures without saying they are assumptions.
- **What it constrained:** the data facts, the protocol, a rule against unstated assumptions.
- **AI answer (summary):**
  - Selection bias: confirmations are not random; bright stars, deep signals and multi-planet systems are confirmed first, so the 590 resolved objects are easier than the remaining candidates.
  - Circularity: part of the confirmations are statistical validations that use the same Kepler measurements, including multiplicity (assumption: as described by Lissauer et al. 2012 and Rowe et al. 2014). A model using `koi_count` may agree with them partly by construction.
  - Columns or values that did not exist in 2017: features taken from T1 may have been updated after T0; evaluate also with the columns present in T0 only.
  - Unknown dates of T1 and third-party copies: the order "T0 before T1" must be documented, not assumed.
  - Label noise: some 2017 false positives were reopened later, so training labels are not ground truth.
  - Stars shared between training objects and candidates: check the result on candidates whose star has no labelled sibling.
  - Reproducibility: record source URL or DOI, query, access date, row count and checksum of each file.
- **What we verified:** T0 has no date column; every T1 row has `koi_vet_date` 2018-08-16; 39 of the 44 shared numeric columns are identical (week 1 notebook); checksums recorded in the README. Re-download from the archive still pending (`AI_AUDIT.md` A1).
- **Decision:** keep the time-travel test, with the checks listed above planned for the final evaluation (subset without siblings, without multiplicity, with 2017 columns only, comparison labelled vs candidates).

## P6 - Diagnosis of a baseline that is too good (constrained) - owner: Marc Chen
- **Run on:** 2026-12-04 - **Owner:** Marc Chen - **Tool:** LLM assistant
- **Decision at stake:** whether the feature set can be trusted, or whether it leaks the label through another route.
- **Prompt:**
  > Context: binary classification of Kepler Objects of Interest (KOI), y = 1 CONFIRMED planet, y = 0 FALSE POSITIVE; 5,852 development rows (31 % positives), 5-fold StratifiedGroupKFold by star (kepid). NASA's vetting outputs (koi_pdisposition, koi_score, koi_fpflag_*, koi_comment, koi_vet_*) and identifiers are already excluded. 106 features remain: transit fit, signal statistics, centroid offsets, stellar parameters with their error bars (koi_steff, koi_slogg, koi_smet, koi_srad, koi_smass and *_err1/_err2), limb-darkening coefficients, magnitudes in 8 bands, multiplicity, and 11 engineered physical ratios.
  > Observation: a depth-1 decision tree (one rule) reaches accuracy 0.827 and PR-AUC 0.608, while our baseline, a logistic regression on six transit parameters (period, duration, depth, planet radius, impact parameter, SNR), reaches accuracy 0.745 and PR-AUC 0.635. The one rule is koi_smet_err2 <= -0.165, the lower error bar of the star's metallicity.
  > 1) A trivial reference should not beat a reasonable baseline on accuracy. Give every plausible explanation, physical or procedural, for why the error bar of the metallicity separates planets from false positives. Say which ones are leakage.
  > 2) For each explanation, propose an experiment we can run on these data to confirm or reject it, with the expected result if it is true.
  > 3) If it is leakage, which other columns are likely to carry the same information, and how do we decide which ones to remove without throwing away real physics? Give a measurable criterion.
  > Do not assume facts about how NASA or astronomers built the catalogue without labelling them as assumptions.
- **What it constrained:** the exact numbers observed, the columns already excluded, the split, the request for testable experiments and a measurable removal criterion, a rule against unstated assumptions.
- **AI answer (summary):**
  - Most likely explanation, leakage: a tight metallicity error bar means the star was observed with a spectrograph, and spectra are taken mainly for candidates that already look promising. The column records the follow-up decision, a consequence of the vetting, not physics.
  - Physical explanations to rule out: false positives (eclipsing binaries, giant stars) may be more frequent among some stellar types; but an error bar itself carries no physics.
  - Experiments: cross-table "has a spectrum" (`koi_smet_err2` above or below the threshold) against the label; a probe model, inside each class, predicting "has a spectrum" from the other features (if it succeeds, the trace is spread over many columns); remove the suspect columns and check whether the one rule changes.
  - Other suspect columns: all stellar error bars, stellar values (a spectroscopic temperature differs from a photometric one), metallicity, limb-darkening coefficients derived from them, magnitudes (bright stars get more follow-up), errors propagated to planet radius and insolation.
  - Criterion: remove groups of columns until the within-class probe stops dropping, and accept the removal if the task score stays within cross-validation noise.
- **What we verified:** cross-table of "star has a spectrum" (koi_smet_err2 > -0.165) against the label: planets 1,538 with a spectrum vs 755 without; false positives 499 vs 4,524. Probe model, inside each class, predicting "has a spectrum": ROC-AUC 1.00 with all features, about 0.80 after removing stellar error bars, stellar values and magnitudes, while the task PR-AUC stays at 0.992 (notebook `02_week2_preparation_baseline.ipynb`, section 8 (d)).
- **Decision:** 31 columns removed; the model uses 75 signal-only features from week 2 on (`AI_AUDIT.md` A4).
