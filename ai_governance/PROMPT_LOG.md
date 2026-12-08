# PROMPT_LOG - AI-use disclosure and high-stakes prompts

## 0. Disclosure

| Item | Tool | Use |
|---|---|---|
| Topic and dataset proposal | Claude (Anthropic), claude.ai | Proposed after prompts P1-P2; accepted by the team |
| Week 1 inspection notebook | Claude | Code drafted by AI; reviewed and executed by M1 owner |
| Week 1 specification | Claude | LaTeX prose drafted by AI; edited by the team; flaws logged in `AI_AUDIT.md` |
| Week 2 notebook (`02_week2_preparation_baseline.ipynb`) | Claude | Code drafted by AI; reviewed and executed by the M1 and M2 owners; leak (d) diagnosed with P6 |
| Week 2 report (`report/Report_Group_Diawara_Courcelle_Chen_Delavictoire.pdf`) | Claude | LaTeX prose drafted by AI; edited by the team; flaws logged in `AI_AUDIT.md` |

AI output is treated as a draft. Every statistical claim in the report is re-computed by a notebook cell; every
flaw found in an AI output is logged in `AI_AUDIT.md`. Trivial lookups (syntax, LaTeX errors) are not logged.

Entry format: date, author, tool, decision at stake, prompt (verbatim), what it constrained, what the AI
returned, what we verified, decision taken.

---

## P1 - Project kick-off (bare prompt)
- **Date:** 2026-11-12 - **Author:** Mohamed Diawara - **Tool:** Claude
- **Decision at stake:** topic, dataset, scope.
- **Prompt (verbatim, French, with the LAB 4 PDF attached):**
  > Voici le projet, ne tiens pas compte de la partie 1: L'objectif avoir la meilleure note et le meille rendu. Mets toi à la place de la prof. Je te laisse tout gérer t'as un seul ordre fais tout ce que tu peux faire en plus ne te limite pas uniquement a ce qui est demande. Tu fais ce qui est demande et ensuite t'innoves. La seule idee que moi j'ai c est de faire une interface 3D(ou plus)en rapport avec notre sujet qui montre bien pour faire une belle presentation Mai's tu peux faire plus le seul garde fou c est toi
- **What it constrained:** nothing statistical. No dataset, no schema, no target, no metric, no leakage rule.
- **What the AI returned:** a predictive-maintenance topic (NASA C-MAPSS turbofan data).
- **Assessment:** a textbook under-specified prompt (Ruta et al. 2025): the AI made every scientific choice alone.
  Kept in the log as the starting point of the bare-to-constrained iteration.

## P2 - Topic redirection (bare prompt)
- **Date:** 2026-11-12 - **Author:** Mohamed Diawara - **Tool:** Claude
- **Decision at stake:** topic.
- **Prompt (verbatim):**
  > Un truc propre en plus avec l'espace ça peut faire une très belle interface avec la made et des fusees.le seul garde fou c est toi ne l'oublie pas tu peux faire tout ce qui te passe a l'esprit tant que c est coherent
- **What it constrained:** the theme (space) only.
- **What the AI returned:** Kepler KOI vetting (binary classification CONFIRMED vs FALSE POSITIVE) on two snapshots
  of the NASA KOI cumulative table, with the undecided candidates used as a "time-travel" test.
- **What we verified (week 1 notebook):** same 9,564 KOIs in both files; 8,214 stars; labels and transitions;
  missing values; provenance (see `AI_AUDIT.md` A1, A2).
- **Decision:** topic accepted. Lesson for the next prompts: state the schema, the assumptions and the leakage
  rules explicitly (P3-P5).

---

## P3 - Column audit for leakage (constrained) - owner: Dorian Courcelle
- **Run on:** 2026-12-04 - **Owner:** Dorian Courcelle - **Tool:** Claude (claude.ai)
- **Decision at stake:** which columns may be used as model inputs.
- **Prompt (copy exactly, then paste the answer below):**
  > Context: binary classification of Kepler Objects of Interest. Target y = 1 if koi_disposition == "CONFIRMED", 0 if "FALSE POSITIVE"; "CANDIDATE" rows are excluded from training. One row = one transit signal; several rows can share a star (kepid).
  > Schema (140 columns): rowid, kepid, kepoi_name, kepler_name, koi_disposition, koi_vet_stat, koi_vet_date, koi_pdisposition, koi_fpflag_nt, koi_fpflag_ss, koi_fpflag_co, koi_fpflag_ec, koi_disp_prov, koi_comment, koi_period, koi_period_err1, koi_period_err2, koi_time0bk, koi_time0bk_err1, koi_time0bk_err2, koi_time0, koi_time0_err1, koi_time0_err2, koi_eccen, koi_eccen_err1, koi_eccen_err2, koi_longp, koi_longp_err1, koi_longp_err2, koi_impact, koi_impact_err1, koi_impact_err2, koi_duration, koi_duration_err1, koi_duration_err2, koi_ingress, koi_ingress_err1, koi_ingress_err2, koi_depth, koi_depth_err1, koi_depth_err2, koi_ror, koi_ror_err1, koi_ror_err2, koi_srho, koi_srho_err1, koi_srho_err2, koi_fittype, koi_prad, koi_prad_err1, koi_prad_err2, koi_sma, koi_sma_err1, koi_sma_err2, koi_incl, koi_incl_err1, koi_incl_err2, koi_teq, koi_teq_err1, koi_teq_err2, koi_insol, koi_insol_err1, koi_insol_err2, koi_dor, koi_dor_err1, koi_dor_err2, koi_limbdark_mod, koi_ldm_coeff4, koi_ldm_coeff3, koi_ldm_coeff2, koi_ldm_coeff1, koi_parm_prov, koi_max_sngle_ev, koi_max_mult_ev, koi_model_snr, koi_count, koi_num_transits, koi_tce_plnt_num, koi_tce_delivname, koi_quarters, koi_bin_oedp_sig, koi_trans_mod, koi_model_dof, koi_model_chisq, koi_datalink_dvr, koi_datalink_dvs, koi_steff, koi_steff_err1, koi_steff_err2, koi_slogg, koi_slogg_err1, koi_slogg_err2, koi_smet, koi_smet_err1, koi_smet_err2, koi_srad, koi_srad_err1, koi_srad_err2, koi_smass, koi_smass_err1, koi_smass_err2, koi_sage, koi_sage_err1, koi_sage_err2, koi_sparprov, ra, dec, koi_kepmag, koi_gmag, koi_rmag, koi_imag, koi_zmag, koi_jmag, koi_hmag, koi_kmag, koi_fwm_stat_sig, koi_fwm_sra, koi_fwm_sra_err, koi_fwm_sdec, koi_fwm_sdec_err, koi_fwm_srao, koi_fwm_srao_err, koi_fwm_sdeco, koi_fwm_sdeco_err, koi_fwm_prao, koi_fwm_prao_err, koi_fwm_pdeco, koi_fwm_pdeco_err, koi_dicco_mra, koi_dicco_mra_err, koi_dicco_mdec, koi_dicco_mdec_err, koi_dicco_msky, koi_dicco_msky_err, koi_dikco_mra, koi_dikco_mra_err, koi_dikco_mdec, koi_dikco_mdec_err, koi_dikco_msky, koi_dikco_msky_err
  > Task: classify EVERY column into exactly one of: (a) measurement of the signal or star available before any verdict, (b) output of NASA's vetting or disposition (contains the answer), (c) identifier or bookkeeping, (d) provenance / pipeline metadata, (e) sky position.
  > Rules: if you are not sure a column is available before the verdict, put it in (b) and say why. Do not invent columns. Output a markdown table: column, class, one-line reason.
  > Then list: 1) the columns whose presence would let a model learn the label directly; 2) at least two indirect leakage routes that a column-by-column check would miss; 3) an experiment that would detect each of them.
- **What it constrained:** schema, target definition, grouping, a conservative fallback rule, output format.
- **AI answer (summary):**
  - (a) measurements: transit fit (period, epoch, duration, depth, ror, impact, incl, sma, dor, prad, teq, insol and their errors), signal statistics (SNR, single/multiple event statistics, number of transits, chi-square), centroid offsets (`koi_fwm_*`, `koi_dicco_*`, `koi_dikco_*`), stellar parameters and errors, limb-darkening coefficients, magnitudes, `koi_count`, `koi_tce_plnt_num`.
  - (b) vetting outputs: `koi_disposition`, `koi_pdisposition`, `koi_score`, `koi_fpflag_nt/ss/co/ec`, `koi_comment`, `koi_vet_stat`, `koi_vet_date`, `koi_disp_prov`.
  - (c) identifiers: `rowid`, `kepid`, `kepoi_name`, `kepler_name`, `koi_datalink_dvr/dvs`. Warning: `kepler_name` is given only to confirmed planets, so it is the label in disguise.
  - (d) provenance: `koi_tce_delivname`, `koi_parm_prov`, `koi_sparprov`, `koi_fittype`, `koi_limbdark_mod`, `koi_trans_mod`, `koi_quarters`. (e) sky position: `ra`, `dec`.
  - Indirect routes a column check misses: several KOIs of the same star on both sides of the split (test: compare CV by row and by star); measurements refined after the object looked interesting, for example stellar parameters updated by follow-up observations (test: check whether a trivial model on those columns does suspiciously well); missing-value patterns produced by how rejected objects were processed (test: score with and without missing indicators); preprocessing fitted before the split.
- **What we verified:** the (b) and (c) lists match the exclusion list applied in `02_week2_preparation_baseline.ipynb` (`audit_columns`); `kepler_name` alone gives 100 % accuracy on the development set; CV by row vs by star measured (leak (b)); the follow-up route was confirmed in week 2 (`AI_AUDIT.md` A4).
- **Decision:** exclude identifiers, vetting outputs, provenance, sky position, `koi_time0` (duplicate of `koi_time0bk`) and fully missing columns: 95 raw measurement features kept.

## P4 - Metric and split design (constrained) - owner: Marc Chen
- **Run on:** 2026-12-04 - **Owner:** Marc Chen - **Tool:** Claude (claude.ai)
- **Decision at stake:** primary metric and validation scheme.
- **Prompt:**
  > Data: 7,316 labelled rows, 31.3 % positives, 6,455 distinct groups (stars, column kepid); up to 6 rows per group; about 100 numeric features with up to 16 % missing values. Goal: rank undecided candidates for follow-up; a false "planet" announcement is costly.
  > 1) Which primary metric should we use, and why not accuracy? Compare PR-AUC, ROC-AUC, F1 and Brier score for this goal, and state what each assumes.
  > 2) Propose a train/test and cross-validation scheme. It must prevent rows of the same star from appearing on both sides, and keep the class ratio. Name the scikit-learn classes.
  > 3) List every preprocessing step that must be fitted inside the cross-validation folds, and what goes wrong if it is fitted before the split.
  > 4) How should we report uncertainty on the test score with grouped data?
  > If any recommendation depends on an assumption about the data, state the assumption and how to check it.
- **What it constrained:** class balance, grouping, cost asymmetry, leakage of preprocessing, uncertainty.
- **AI answer (summary):**
  - Primary metric PR-AUC: it focuses on the positive class and on ranking, which is the use case; accuracy is misleading (69 % by always answering "false positive"); ROC-AUC is useful but optimistic when many negatives are easy; F1 depends on a threshold; Brier score measures calibration, to report next to PR-AUC.
  - Split: hold out about 20 % of the stars with `StratifiedGroupKFold` (groups = `kepid`), then 5-fold `StratifiedGroupKFold` on the rest.
  - Fit inside the folds: imputation, scaling, feature selection, resampling if any, hyperparameter search (nested), calibration. Fitting them before the split leaks statistics of the validation rows.
  - Uncertainty: bootstrap the test set by star (resample whole stars), not by row. Assumption: stars are independent; check the number of KOIs per star.
- **What we verified:** positive rate 31.3 %, 7,316 labelled KOIs on 6,455 stars, recomputed in the week 2 notebook; development and test positive rates 0.313 / 0.314 after the split; no star on both sides (assert).
- **Decision:** PR-AUC primary, ROC-AUC, F1, precision and recall secondary, accuracy reported but never used to choose; 20 % of stars held out; 5-fold `StratifiedGroupKFold`; all preprocessing inside a `Pipeline`; bootstrap by star planned for the final test score.

## P5 - Validity of the time-travel test (constrained) - owner: Raphael Delavictoire
- **Run on:** 2026-12-04 - **Owner:** Raphael Delavictoire - **Tool:** Claude (claude.ai)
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
- **Run on:** 2026-12-04 - **Owner:** Marc Chen - **Tool:** Claude (claude.ai)
- **Decision at stake:** whether the feature set can be trusted, or whether it leaks the label through another route.
- **Prompt (copy exactly, then paste the answer below):**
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
