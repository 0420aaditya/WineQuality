# Learning Log

A record of what I (the student) have learned, in my own words, session by session.  
This supports Phase 0–13 gates and helps me defend the work independently.

## Session 01 — Day 01 (2026-12-29)

**Current phase:** Phase 0 — Assignment and environment readiness (starting; Day 01 foundations introduced).

### Concepts introduced (plain English)
- **Dataset:** a table of information, like a spreadsheet.
- **CSV:** a plain-text spreadsheet where values are separated by commas; first line = column names.
- **Row / observation:** one wine sample.
- **Column / feature:** one measurement about a wine (e.g., `alcohol`, `pH`).
- **Target / label:** the column we want to predict (`quality`, the human taste score).
- **Missing value:** a blank cell (0 in this file).
- **Duplicate row:** an exact copy of another row (1177 in this file).
- **Class imbalance:** some scores are much more common than others (most wines are 5 or 6).
- **Correlation vs causation:** two measurements moving together does not prove one causes the other.
- **Data leakage:** letting a model see test/answer information too early (e.g., same duplicate in train and test).

### What we actually did
- Re-verified the environment: Python 3.15.3 in `.venv`, pip 26.3.1, core packages installed and imported.
- Re-located and verified `wine-quality-white-and-red.csv`: 6497 rows, 13 columns, 0 missing values, 1177 duplicates.
- Copied raw data unchanged to `data/raw/`.
- Restructured project folders to match the master prompt (`src/`, `scripts/`, `models/`, `tests/`, `outputs/logs/`, docs).
- Created and ran `notebooks/00_project_setup.ipynb` (Day 01 hands-on tour with real rows, counts, chart, quiz).
- Wrote `docs/understand_the_dataset_from_scratch.md` and `docs/coursework_requirements_checklist.md`.

### My explanation in my own words (Day 01 teach-back, 2026-12-29)
1. **One row:** "the data sample of a wine represented by various chemicals like sugar, alcohol and so on." — ✅ correct (add: 12 inputs + the quality score).
2. **Target:** "Quality is the target and it means what are the compositions required to make the wine with a quality..." — ⚠️ correct that `quality` is the target, but needs refinement: `quality` is the **human taste score (3–9)**, NOT the compositions. The compositions are the inputs; the model learns to map inputs → score.
3. **Duplicates (after teaching, 2026-12-29):** "the identical rows let ML model to memorize rather than learning" — ✅ correct (test score becomes misleading / data leakage).
4. **Target rephrased (2026-12-29):** "Quality is the target... score given to the wine based on its composition and other 12 rows are independent variables that allow us to predict the quality later by the model" — ✅ correct (term to learn next: the 12 inputs are called *features/predictors*).

### Remaining questions
- Confirm current coursework requirements / AI-use policy with tutor.
- Confirm official dataset licence from the Kaggle source.
- Later: decide how to frame `quality` (regression vs classification) and how to handle duplicates.

### Mistakes corrected
- Earlier I could not find the CSV; it was restored to the project folder and re-verified on Dec 29.

### Confidence level (self-rate 1–5)
- Understanding what a row/column/target is: __ / 5
- Explaining why duplicates/imbalance matter: __ / 5
- Confidence with Python so far: __ / 5

### Gate 0 status
- **PASS (with flagged items)** — student explained in their own words: one row = one wine sample, `quality` = target score, 12 inputs = independent variables/predictors, duplicates cause memorisation and misleading test scores.
- **Flagged for tutor confirmation (not blocking):** current deadline/word count/referencing style/AI-use policy, and Kaggle licence details.

---

## Session 02 — Day 02 (2026-12-29)

**Current phase:** Phase 1 — Python, data and ML foundations (Gate 1 IN PROGRESS).

### Today's one main concept
**Variables and basic Python data types** (`str`, `int`, `float`, `bool`, `None`, `type()`, `print()`).

### Concepts introduced
- A **variable** is a named box holding a value.
- `str` = text in quotes; `int` = whole number; `float` = decimal; `bool` = True/False; `None` = unknown/no value.
- `type(x)` tells you what kind of value is in the box; `print()` shows it on screen; `#` starts a comment.

### Task given
Run the small wine-variable cell in `notebooks/02_python_fundamentals.ipynb` (Section 2), change `quality_score` to 7, observe `is_high_quality`, and answer knowledge checks.

### My explanation in my own words
*(To be filled in after the student's teach-back.)*

### Remaining questions / mistakes corrected
- Student reported already knowing Python basics; Day 02 variable drill skipped in favour of a short Gate 1 diagnostic covering Python + pandas + ML concepts.

### Confidence level (self-rate 1–5)
- Variables and types: __ / 5

### Gate 1 status
- **PASS (self-reported, semester 1 Python fundamentals)** — student confirmed Python basics, pandas/statistics/plot concepts and supervised vs unsupervised / regression / classification / clustering are already known. Practical application will be evidenced in Phase 2+ notebooks.

---

## Session 03 — Phase 2: Dataset acquisition and verification (2026-12-29)

### Concepts learned / applied
- Provenance, licence (CC BY 4.0), citation, raw-file integrity (size, SHA-256, checksum comparison).
- Structure check: shape, dtypes, summary statistics, missing values, exact duplicates, class balance, plausible ranges.
- Verifying dataset against reservation description and Kaggle documentation.

### What we implemented
- Verified Kaggle source `ruthgn/wine-quality-data-set-red-white-wine` + UCI original; recorded CC BY 4.0 and Cortez et al. (2009) citation.
- Created and executed `notebooks/01_dataset_understanding.ipynb` (clean top-to-bottom run, saved outputs).
- Created `docs/dataset_card.md`; updated `references/sources.md` and `docs/decision_log.md` (D003).

### Evidence
- 6497 × 13; 0 missing; 1177 duplicates (18.10%); white 4898 / red 1599; `quality` 3–9; SHA-256 identical between root and `data/raw/`.

### Gate 2 status
- **PASS** (measured facts documented, provenance/licence verified, data dictionary complete; knowledge check questions posed to student).
- Pending student decision later: duplicate handling (D004), target framing (D005), red/white strategy (D006), evaluation design (D007).

---

## Session 04 — Phase 3: Research problem, literature & design (2026-12-29)

### Concepts applied
- Formulating primary vs secondary research questions, aim and measurable objectives.
- Literature review discipline: verified DOI/abstract, recorded question/data/method/findings/limitations; no invented citations.
- Problem framing (regression vs classification), justification of thresholds, metric selection before fitting, leakage-safe evaluation design, suitability of each declared algorithm.

### What we implemented
- `docs/literature_review_notes.md` — verified Cortez et al. (2009), Larkin & McManus (2020), Jain et al. (2023), Kaggle/UCI docs.
- `docs/research_plan.md` — primary question, secondary questions, objectives, framing proposals, evaluation design, algorithm suitability, limitations, Gate 3 knowledge check.
- Updated `docs/decision_log.md` (D005–D007) and `references/sources.md`.

### Student teach-back (2026-12-29)
- Regression: "primarily for numeric prediction of quality" — ⚠️ right direction; needs the key justification (**ordered grade**: error of 1 point < error of 4 points, per Cortez et al. 2009) and limitation (discrete, subjective score; linear assumption).
- Confused "two metrics against class imbalance" with "duplicate rows" — duplicates are a *data* issue (leakage), not a *metric*. Taught: **balanced accuracy** and **macro-F1** (with per-class recall/precision).
- Still to answer: why `quality` is excluded from K-Means fitting; confirm classification framing (D005), duplicates (D004), red/white (D006).

### Decisions confirmed by student (2026-12-29)
- D004: drop exact duplicates **only in the working/train/test data**, keep original raw CSV unchanged. ✅
- D005: regression on numeric `quality` + multiclass classification 3–9 (no invented bins). ✅

### Final Gate 3 teach-back (2026-12-29)
- **K-Means exclusion:** ✅ "K-Means groups wines using only their chemistry; we look at quality only afterwards to describe the groups — using it during fitting would be cheating on an unsupervised task."
- **Macro-F1:** ✅ understood as giving every grade (including rare ones) the same weight as common grade 6 (small wording clarification: it averages F1 across *all* classes, not just giving rare classes extra weight).
- **Balanced accuracy:** ✅ core idea correct (checks each class's recall/completeness instead of total correct count); small clarification: balanced accuracy = **average of per-class recall**, while **precision** combines with recall to form **F1** (used in macro-F1).

### Gate 3 status
- **PASS** — primary question, objectives, literature, decisions (D004, D005 agreed; D006/D007 proposed), justified metrics and suitability documented in `docs/research_plan.md`.

---

## Session 05 — Phase 4: Exploratory Data Analysis (2026-12-29)

### Concepts applied
- EDA discipline before modelling; distributions, histograms/KDE, skewness, boxplots/IQR outliers, group comparisons, Pearson correlation, correlation matrix and multicollinearity.
- Evidence-to-decision mapping: separating *data* issues (duplicates, skew, outliers) from *evaluation* issues (imbalance).
- Association vs causation; saving reproducible figures/tables for the report.

### What we implemented
- Created and executed `notebooks/05_eda.ipynb` (clean top-to-bottom run, saved outputs); removed the superseded combined draft `notebooks/04_dataset_understanding_and_eda.ipynb`.
- Saved 6 figures (`outputs/figures/fig01`–`fig06`) and 8 tables (`outputs/tables/table01`–`table08`).
- Wrote `docs/eda_findings.md` with measured values and explicit interpretations.

### Key measured findings
- Quality 5–6 = 76.56%; 3 and 9 very rare (0.46% / 0.08%).
- Strongest correlations with quality: alcohol +0.444, density -0.306, volatile acidity -0.266.
- Red vs white differ sharply (residual sugar 2.54 vs 6.39; total SO₂ 46.47 vs 138.36; volatile acidity 0.53 vs 0.28).
- Input multicollinearity: free/total SO₂ +0.721, density/alcohol -0.687, sugar/density +0.553.
- Outliers kept (plausibly real wines); duplicates inspected but untouched in raw.

### Gate 4 status
- **IN PROGRESS** — EDA complete and documented; awaiting student's answers to the 3 knowledge-check questions before Phase 5 (preprocessing).
