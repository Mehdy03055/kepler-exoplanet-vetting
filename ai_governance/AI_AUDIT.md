# AI_AUDIT - "Catch & Correct" report

Each entry: what the AI produced, why it is wrong or incomplete, how it was caught, root cause, fix, and how the
fix was verified. Target for the final submission: at least 4 substantive entries, at least 1 per student.

| ID | Week | Owner | Flaw (short) | Severity | Status |
|---|---|---|---|---|---|
| A1 | 1 | Raphael Delavictoire | Snapshots described as "2017" and "later" without verifiable provenance | High (validity of the time-travel test) | Partly fixed |
| A2 | 1 | Dorian Courcelle | "Shared columns are identical" hid that NASA's false-positive flags differ | High (target leakage) | Fixed |
| A3 | 1 | Mohamed Diawara | First topic proposal (C-MAPSS) did not fit the brief | Low (scoping) | Fixed |
| A4 | 2 | Marc Chen | Initial feature set kept columns that reveal astronomers' follow-up | High (indirect target leakage) | Fixed |
| A5 | 3 | Raphael Delavictoire | Week 2 report referred to "our full model" before any model was chosen | Low (reporting) | Fixed |
| A6 | 3 | Dorian Courcelle | Untested explanation of why the filter method fails | Medium (wrong scientific claim) | Fixed |
| A7 | 3 | Marc Chen | Stable-feature subset scored with a leaky cross-validation | Medium (selection leakage) | Fixed |
| A8 | 3 | Mohamed Diawara | Imputer, scaler and selectors fitted on all development data before cross-validation | High (preprocessing leakage, penalised by the brief) | Fixed |
| A9 | 4 | Raphael Delavictoire | Time-travel features not proven available in 2017 | High (validity of the headline claim) | Fixed (strict variant reported) |

---

## A1 - Snapshots described as "2017" and "later" without verifiable provenance
- **AI output:** the two files presented as a "2017" and a "later" snapshot of NASA's table; the planned time-travel validation relies on that ordering.
- **Why it is a flaw:** a time-travel test is only valid if the dates and the origin of the files are known.
- **Prompt that caught it:**
  > You say T0 dates from 2017 and T1 from later. What is that based on? Give me the code that prints every date column of each file and its distinct values. If no date proves it, say so, and say what it changes for a test that compares labels before and after.
- **How caught:** `provenance()` in the week 1 notebook: T0 has no date column; in T1 all 9,564 rows have `koi_vet_date` = 2018-08-16.
  A second check (checksums) traced both files to third-party GitHub copies:
  T0 = `cumulative.csv` of doguilmak/Predict-Kepler-Exoplanet-Search-Results (a copy of NASA's Kaggle release);
  T1 = `KOI_Cumulative_clean.csv` of prantikmedhi/nasa-koi-classification (single commit, 2026-07-07).
- **Root cause:** file names taken at face value; source not recorded at download time.
- **Fix:** sources, checksums and dates now printed by the notebook and stated in the report; T1's labels are described as "dated at most July 2026".
- **Still open:** re-download the table from the NASA Exoplanet Archive (DOI 10.26133/NEA4) with access date and row count (the archive was not reachable from our working environment).

## A2 - "Shared columns are identical" hid that NASA's false-positive flags differ
- **AI output:** the report draft stated that "the 39 numeric columns present in both snapshots are identical:
  only the labels changed".
- **Why it is a flaw:** the two files share 44 numeric columns, not 39. The 5 that differ are `rowid` and NASA's four
  false-positive flags `koi_fpflag_nt`, `koi_fpflag_ss`, `koi_fpflag_co`, `koi_fpflag_ec`. These flags are vetting
  outputs: they encode the verdict. A statement that hides them understates the leakage risk of the dataset.
- **Prompt that caught it:**
  > How many numeric columns do the two files have in common? List the ones that differ, not only the ones that are identical, and for each say whether it contains information about the verdict.
- **How caught:** `check_consistency()` in the week 1 notebook lists the differing columns explicitly.
- **Root cause:** the AI summarised a check by its reassuring part and dropped the exceptions.
- **Fix:** report sentence corrected ("of the 44 shared numeric columns, 39 are identical; the others are a row
  counter and NASA's four false-positive flags, which are part of the verdict"); the four flags are flagged for
  exclusion in the week 2 column audit (see PROMPT_LOG P3).
- **Verification:** notebook output `{'shared_numeric': 44, 'identical': 39, 'different': ['koi_fpflag_co',
  'koi_fpflag_ec', 'koi_fpflag_nt', 'koi_fpflag_ss', 'rowid']}`.

## A3 - First topic proposal did not fit the brief
- **AI output:** after an unconstrained kick-off prompt, the AI proposed NASA C-MAPSS turbofan degradation (predictive maintenance).
- **Why it is a flaw:** C-MAPSS is simulated data and did not match the theme the team wanted; the proposal was made without checking the brief's criteria (topic linked to the major and to the team's interest, real open data).
- **Prompt that caught it:**
  > Is this dataset real or simulated? Is it linked to my major and to the requested theme? Check it against the instructions in the PDF and propose an alternative that meets every constraint.
- **How caught:** team review of the proposal against the brief, then the prompt above.
- **Root cause:** first request with no selection criteria; the constrained version is PROMPT_LOG P1.
- **Fix:** topic changed to Kepler KOI vetting: real NASA data, citable DOI, a later snapshot that allows a time-travel test.
- **Verification:** dataset checked in the week 1 notebook (size, labels, missing values, provenance).

## A4 - Initial feature set kept columns that reveal astronomers' follow-up
- **AI output:** after excluding identifiers and NASA's vetting outputs (column audit, PROMPT_LOG P3), the AI's first feature set (106 features: 95 measurements + 11 engineered) still contained stellar error bars, stellar parameters and multi-band magnitudes.
- **Why it is a flaw:** these columns record whether astronomers had already re-observed the star with a spectrograph, which they do mostly for promising candidates. The model can learn "this star got attention" instead of "this signal is a planet".
- **How caught:** a trivial reference was too good. The one-rule baseline (depth-1 tree) reached PR-AUC 0.608 and accuracy 0.827, above the accuracy of the logistic baseline (0.745). Its rule was `koi_smet_err2 <= -0.165`: the lower error bar on the star's metallicity, which is tight only when a spectrum was taken.
- **Root cause:** the column audit checked whether each column *is* a verdict, not whether it *reveals* the follow-up behind the verdict.
- **Measurement:** of confirmed planets, 1,538 stars had a spectrum vs 755 photometry only; of false positives, 499 vs 4,524. A probe model trained, inside each class, to predict "has a spectrum" from the features (development stars, 5-fold CV by star):

  | Features | n | Probe AUC within planets / false positives | Task PR-AUC |
  |---|---|---|---|
  | All | 106 | 1.00 / 1.00 | 0.994 |
  | minus stellar error bars, metallicity, limb darkening | 87 | 0.94 / 0.91 | 0.992 |
  | minus stellar values | 83 | 0.85 / 0.85 | 0.991 |
  | minus magnitudes | 75 | 0.82 / 0.78 | 0.992 |

  Task PR-AUC measured with an off-the-shelf gradient boosting, used only as a measuring instrument.
- **Fix:** 31 columns removed; from week 2 on, the model sees 75 signal-only features.
- **Verification:** `notebooks/02_week2_preparation_baseline.ipynb`, section 8 (d), and `outputs/week2_results.json`: the probe falls from 1.00 to about 0.80 while the task score barely moves; after removal the one-rule baseline switches to `koi_count <= 1.5` (number of signals on the star), a legitimate physical effect, accuracy 0.808. The residual probe (~0.8) is expected: a deep, clean, well-centred transit is both what makes a planet and what convinced astronomers to look again. It is kept as a limitation.

## A5 - Week 2 report referred to "our full model" before any model was chosen
- **AI output:** the draft of the week 2 report quoted the group-leak effect "for our full model" (PR-AUC 0.9936 by star vs 0.9942 by row).
- **Why it is a flaw:** in week 2 no model has been selected; the number came from an untuned gradient boosting used as a measuring instrument. The wording anticipated week 3 results.
- **How caught:** consistency review of the weekly reports.
- **Fix:** wording changed to "an off-the-shelf gradient boosting, used only as a measuring instrument"; the corrected wording is the one in the submitted week 2 report, and week 3 starts from that open point.

## A6 - Untested explanation of why the filter method fails
- **AI output:** the AI explained the poor score of mutual-information filtering at small k by redundancy ("the filter picks redundant features"), based on the mean absolute correlation of the selected features.
- **Why it is a flaw:** the claim was not tested; mean correlation does not show that redundancy causes the drop.
- **How caught:** we asked for an experiment instead of an argument. Same top-k MI features given to two models:

  | Features (top-k chosen inside each training fold) | Logistic regression PR-AUC | Boosting PR-AUC |
  |---|---|---|
  | MI top 5 (5.0 centroid features on average) | 0.425 | 0.713 |
  | MI top 10 (8.2 centroid features on average) | 0.725 | 0.949 |

  Several of these features are signed centroid offsets whose rank correlation with the label is close to zero (Spearman 0.02-0.04): a large offset in either direction means false positive. (The first version of this experiment, before the A8 fix, gave 0.443 / 0.715 and 0.692 / 0.914: same conclusion.)
- **Correct explanation:** the filter selects features that are informative but non-linearly (centroid offsets matter in either direction); a linear model cannot use them, a tree model can. The filter's weakness is model-agnosticism, not mainly redundancy.
- **Fix:** report text and figure caption rewritten from the experiment (`03_week3_models_experiments.ipynb`, section 5).

## A7 - Stable-feature subset scored with a leaky cross-validation
- **AI output:** after stability selection on the whole development set, the AI reported the cross-validated score of the selected subset (logistic regression 0.984 vs 0.981 with all 75 features).
- **Why it is a flaw:** the subset was chosen using all development data, including the validation folds that then scored it: a mild selection leak (Lab 4 Q5).
- **How caught:** protocol check "was any choice made outside the folds?".
- **Fix:** nested cross-validation: stability selection is rerun inside each outer training fold (16-18 features kept), and the subset is scored on the outer validation fold.
- **Verification (after fix):** logistic regression 0.984 nested vs 0.985 leaky; boosting 0.990 nested vs 0.991 leaky. The leak was real but small here (n >> d).

## A8 - Imputer, scaler and selectors fitted on all development data before cross-validation
- **AI output:** in the feature-selection section, several diagnostics fitted `SimpleImputer` + `StandardScaler` (and sometimes the selector) on the whole development set, then used the result in or before a cross-validation: the mutual-information ranking for the "top-k" experiment, the count of features kept by L1 (used to choose the penalty C), the noise probes kept at ~20 features, and stability selection (A7).
- **Why it is a flaw:** statistics of the validation folds leak into the training of the pipeline. This is exactly the pattern the project brief penalises ("fitting scalers, imputers… prior to train/validation split").
- **How caught:** line-by-line review of every `fit` / `fit_transform` outside a `Pipeline` in the week 3 code.
- **Root cause:** code written to *inspect* what a selector picks, by fitting it once on all data, then reused for scoring.
- **Fix:** every step is now either inside a `Pipeline` evaluated by the grouped CV, or fitted on each training fold only (`fold_fit()`); the penalty C is chosen from feature counts averaged over training folds; the week 2 EDA was also checked to use development stars only.
- **Verification (before -> after):**

  | Quantity | Before | After |
  |---|---|---|
  | MI top 5: logistic regression / boosting | 0.443 / 0.715 | 0.425 / 0.713 |
  | MI top 10: logistic regression / boosting | 0.692 / 0.914 | 0.725 / 0.949 |
  | L1 features kept per C | 11, 16, 26, 31, 42, 66, 93 | 7, 16, 23, 28, 43, 66, 93 (mean over folds) |
  | Noise probes kept at ~20 features | 0 / 0 / 0 | 0 / 0 / 0 in every fold |
  | Stable features (whole development set) | 16 | 20 (C re-chosen without leakage) |
  

## A9 - Time-travel features not proven available in 2017
- **AI output:** the time-travel validation scored the 2017 candidates with 75 features taken from the later file, and presented the result as "predictions made with 2017 knowledge".
- **Why it is a flaw:** 55 of the 75 features come from columns absent from the 2017 file; nothing proves they were available in 2017.
- **How caught:** comparison of the feature list with the columns of the 2017 file during the leakage review of the week 4 code.
- **Fix:** strict variant added: same frozen model, only the 20 features whose columns exist in the 2017 file. Both results are reported; the claim is worded accordingly.
- **Verification:** `04_week4_final_evaluation.ipynb`, section 5, check 7: strict model time-travel ROC-AUC 0.931 (vs 0.966), top 100 candidates: 74 confirmed, 26 open, 0 rejected; test PR-AUC 0.964 [0.950, 0.978]. The conclusion holds with a smaller margin.
