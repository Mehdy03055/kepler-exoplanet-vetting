# Vetting Kepler Planet Candidates with Machine Learning

ESILV A4 - Machine Learning project (Prof. Nédra Mellouli), Group Diawara, Courcelle, Chen, Delavictoire
Mohamed Diawara, Dorian Courcelle, Marc Chen, Raphael Delavictoire

**Status: Week 2 - Data preparation and baseline.**

## Structure
```
Group_Diawara_Courcelle_Chen_Delavictoire_DS_Project/
|- requirements.txt            pinned versions
|- README.md
|- data/                       the two snapshots of the KOI cumulative table
|- notebooks/
|  |- 01_week1_dataset_inspection.ipynb   load, consistency, labels, missing values, provenance
|  |- 02_week2_preparation_baseline.ipynb leakage audit, features, split by star, EDA, baseline, leak measurements
|- figures/                    written by the notebooks
|- outputs/                    week2_results.json: every number quoted in the week 2 report
|- report/
|  |- Report_Group_Diawara_Courcelle_Chen_Delavictoire.pdf      week 2 report (LaTeX)
|- ai_governance/
   |- CONTRIBUTIONS.md         module ownership matrix
   |- PROMPT_LOG.md            AI-use disclosure and high-stakes prompts
   |- AI_AUDIT.md              flaws caught in AI outputs and how they were fixed
```

## Run
```
pip install -r requirements.txt
cd notebooks
jupyter nbconvert --to notebook --execute --inplace 01_week1_dataset_inspection.ipynb
jupyter nbconvert --to notebook --execute --inplace 02_week2_preparation_baseline.ipynb
```
All paths are relative to the project root. Week 2 runs in about one minute; seeds are fixed (split: 42, cross-validation: 0), so the numbers are reproducible.

## Data
NASA Exoplanet Archive, Kepler Objects of Interest cumulative table, DOI 10.26133/NEA4.
- `data/koi_cumulative_2017.csv`: NASA's release on Kaggle (*Kepler Exoplanet Search Results*), 9,564 rows, 50 columns, via the public GitHub copy doguilmak/Predict-Kepler-Exoplanet-Search-Results (MD5 871318df3ee31648eee1f976365f28d2). Training labels.
- `data/koi_cumulative_later.csv`: full archive table, 9,564 rows, 140 columns, KOI vetting date 2018-08-16, from the public GitHub copy prantikmedhi/nasa-koi-classification (`KOI_Cumulative_clean.csv`, commit of 2026-07-07; MD5 d50f2b1d2b3b1ff57b07a8dff1d79c95). Measurements and later dispositions. Re-download from the archive pending: see `ai_governance/AI_AUDIT.md`, entry A1.
