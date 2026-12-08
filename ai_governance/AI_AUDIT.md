# AI_AUDIT - "Catch & Correct" report

Each entry: what the AI produced, why it is wrong or incomplete, how it was caught, root cause, fix, and how the
fix was verified. Target for the final submission: at least 4 substantive entries, at least 1 per student.

| ID | Week | Owner | Flaw (short) | Severity | Status |
|---|---|---|---|---|---|
| A1 | 1 | Raphael Delavictoire | Snapshots described as "2017" and "later" without verifiable provenance | High (validity of the time-travel test) | Partly fixed |
| A2 | 1 | Dorian Courcelle | "Shared columns are identical" hid that NASA's false-positive flags differ | High (target leakage) | Fixed |
| A3 | 1 | Mohamed Diawara | First topic proposal (C-MAPSS) did not fit the brief | Low (scoping) | Fixed |
| A4 | 2 | Marc Chen | Initial feature set kept columns that reveal astronomers' follow-up | High (indirect target leakage) | Fixed |

---

## A1 - Snapshots described as "2017" and "later" without verifiable provenance
- **AI output:** the two files presented as a "2017" and a "later" snapshot of NASA's table; the planned time-travel validation relies on that ordering.
- **Why it is a flaw:** a time-travel test is only valid if the dates and the origin of the files are known.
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
- **How caught:** team review of the proposal against the brief.
- **Root cause:** bare prompt with no selection criteria (see PROMPT_LOG P1).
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
