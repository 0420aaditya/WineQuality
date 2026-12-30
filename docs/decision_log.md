# Decision Log

Every major project decision: what, alternatives, evidence, reason, disadvantages, date.

## D001 — Project folder and structure (2026-12-12; restructured 2026-12-29)
- **Decision:** Work in `/Users/addy/SunwaySem3/AI_ML/Projects/WineQualityCheck`; restructured on Dec 29 to match the master prompt (`data/raw`, `data/processed`, `notebooks`, `src`, `scripts`, `models`, `tests`, `outputs/figures|tables|logs`, `docs`, `references`).
- **Alternatives:** `~/Developer/WineQualityML/`; keep flat folder.
- **Evidence:** Dataset CSV and plan files already in this folder.
- **Reason:** Preserve existing work and data; align folder structure with coursework master prompt.
- **Disadvantages:** Some earlier notebooks use a 01–03 numbering that includes extra beginner foundations; documented in README.
- **Status:** Done (approved by user for restructuring).

## D002 — Python environment (2026-12-12)
- **Decision:** Use project `.venv` with Homebrew Python 3.15.3 (arm64); no global/sudo pip; no removal of existing software.
- **Alternatives:** Install Python 3.12/3.13 via Homebrew for maximum ecosystem compatibility; use system Python 3.9.6.
- **Evidence:** Dry-run wheel check and full install + import verification passed on 3.15.3; core packages installed (see `requirements.txt` and `SETUP_GUIDE.md`).
- **Reason:** Avoid unnecessary system-level changes; verified working.
- **Disadvantages:** Newer Python may limit optional libraries (e.g., TensorFlow not installed).
- **Status:** Done.

## D003 — Dataset identity (2026-12-29)
- **Decision:** Use `wine-quality-white-and-red.csv` (local file, 390,514 bytes), copied unchanged to `data/raw/wine-quality-white-and-red.csv`.
- **Source stated by student (master prompt):** Kaggle `https://www.kaggle.com/datasets/ruthgn/wine-quality-data-set-red-white-wine`.
- **Evidence measured from file:** 6497 rows x 13 columns; 0 missing; 1177 duplicate rows; white 4898 / red 1599; quality 3–9.
- **Reason:** Student confirmed this file is the dataset for the project.
- **Disadvantages / open items:** none now — source, licence and citation verified on 2026-12-29 (CC BY 4.0, attribution required in report/ZIP).
- **Status:** Done (Phase 2 verified; see `docs/dataset_card.md` and `references/sources.md`).

## D004 — Duplicate handling (DECIDED 2026-12-29)
- **Options considered:** (A) Drop exact duplicates before splitting; (B) keep if genuinely separate measurements.
- **Evidence:** 1177 exact duplicate rows (18.1% of 6497 rows).
- **Decision:** **Drop exact duplicates from the working dataset BEFORE creating train/test splits — while keeping the original raw CSV (`wine-quality-white-and-red.csv` and `data/raw/`) completely unchanged.**
- **Reason:** Student explicitly confirmed: original dataset stays intact; deduplication applies only to the working/training/testing data. Prevents identical rows landing in both train and test (memorisation/leakage).
- **Disadvantages:** removes 1177 rows (18.1%), reducing sample size; if duplicates were genuinely independent repeated measurements, information is lost. Note for future sensitivity check.
- **Status:** Agreed; to be implemented in Phase 5 preprocessing.

## D005 — Target framing: regression vs classification (DECIDED 2026-12-29)
- **Options considered:** (A) `quality` as ordered numeric regression (proposed primary); (B) multiclass classification 3–9; (C) literature-based binary `quality >= 7`; (D) arbitrary low/medium/high bins (rejected as unjustified).
- **Evidence:** `quality` is an ordinal integer 3–9, imbalanced (mostly 5–6); Cortez et al. (2009) used regression to preserve grade order; Jain et al. (2023) used `>=7` binary.
- **Decision:** **Regression on numeric `quality` (primary) + multiclass classification 3–9 (for Decision Tree, SVM, Neural Network).** No invented bins; binary `>=7` may be used only as a clearly labelled literature-based sensitivity check if needed later.
- **Reason:** regression preserves grade order; multiclass preserves all score information; student agreed.
- **Disadvantages:** regression assumes approximate linearity on a discrete ordinal score; multiclass has very rare classes (3, 9) needing per-class metrics.
- **Status:** Agreed; implemented from Phases 7–8 onward.

## D006 — Red/white strategy (PENDING student approval)
- **Proposal:** Combined dataset with `type` as a feature + red/white subgroup comparisons.
- **Alternatives:** Separate red and white models (as in Cortez et al., 2009); combined without `type` (not recommended).
- **Evidence:** 4898 white vs 1599 red; different distributions (Phase 2/EDA); Cortez et al. (2009) analysed separately.
- **Status:** Proposed; awaiting student agreement.

## D007 — Evaluation design (proposed in `docs/research_plan.md`)
- **Decision:** Seed 42; deduplicate before split (pending D004); stratified 80/20 train/test; 5-fold stratified CV on training only; `Pipeline`/`ColumnTransformer` fit on training only; test set touched once per selected model; baselines + task-appropriate metrics.
- **Reason:** Fair, leak-free comparison; avoids test-set tuning.
- **Status:** Proposed; to be implemented from Phase 5 onward.
