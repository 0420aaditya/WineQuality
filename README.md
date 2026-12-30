# Wine Quality Machine Learning Coursework (Learning-First, Day 01)

Beginner-friendly, reproducible coursework project for **CMP6202 Artificial Intelligence and Machine Learning** (Birmingham City University, per the student-supplied brief — verify current requirements with your tutor).

**Primary learning source:** `wine_quality_coursework_learning_first_master_prompt.md` (gated, learning-first roadmap).  
**Earlier project plan:** `wine_quality_project_plann.md` (supplementary).

## Current status (2026-12-29)
- **Phases 0–2: PASS.** Phase 0 (assignment/environment), Phase 1 (Python/ML foundations, self-reported from semester 1), Phase 2 (dataset verification) complete.
- **Phases 0–3: PASS.** Research question, verified literature, agreed decisions (D004 duplicates dropped on working data only; D005 regression + multiclass 3–9) in `docs/research_plan.md`.
- **Phase 4 — EDA complete** (`notebooks/05_eda.ipynb`, `docs/eda_findings.md`, 6 figures + 8 tables); **Gate 4 knowledge check pending**.
- **Next:** Phase 5 — preprocessing and leakage-safe pipelines.
- Environment: verified `.venv` (Python 3.15.3 arm64), core packages installed — see `SETUP_GUIDE.md`.
- VS Code 1.151.1 (arm64), Git 2.56.1, `ms-python.python`, `ms-python.vscode-pylance` installed; `ms-toolsai.jupyter` extension **not** currently installed (JupyterLab in `.venv` works).
- Dataset: `wine-quality-white-and-red.csv` present and verified (6497 rows x 13 columns, 0 missing, 1177 duplicates); raw copy in `data/raw/`.
- Source stated by student: https://www.kaggle.com/datasets/ruthgn/wine-quality-data-set-red-white-wine (licence/details to verify).

## Important: final submission format
The brief requires **ONE ZIP** containing:
1. Report (PDF or Word, ~3,000 words — confirm with tutor)
2. Dataset CSV (check licence/redistribution terms)
3. Python **`.py` scripts** — notebooks alone are **not** sufficient

We use notebooks for learning and experimentation; reusable `.py` scripts will be built in `src/`, `scripts/` and tested independently (Phase 11).

## Folder structure (restructured Dec 29 to match master prompt)
```text
.
├── data/
│   ├── raw/                     # raw dataset copy (unchanged)
│   └── processed/               # reproducible processed outputs
├── notebooks/                   # learning / EDA / experimentation
│   ├── 00_project_setup.ipynb               # START HERE (Day 01 dataset tour + env check)
│   ├── 01_dataset_understanding.ipynb        # Phase 2 verified dataset profile
│   ├── 02_python_fundamentals.ipynb          # reference: Python basics (semester 1 review)
│   ├── 03_python_data_science_tools.ipynb    # reference: pandas/NumPy/plots
│   └── 05_eda.ipynb                          # Phase 4 EDA (executed, saves figures/tables)
├── src/                         # reusable Python modules (Phase 11)
├── scripts/                     # runnable .py entry points (Phase 11)
├── models/                      # saved model artifacts if needed
├── tests/                       # tests for final scripts
├── outputs/
│   ├── figures/
│   ├── tables/
│   └── logs/
├── docs/
│   ├── coursework_requirements_checklist.md
│   ├── learning_log.md
│   ├── decision_log.md
│   ├── data_dictionary.md
│   └── understand_the_dataset_from_scratch.md
├── references/
│   └── sources.md
├── requirements.txt
├── SETUP_GUIDE.md
└── README.md
```
*Note on notebook numbering:* Phase 2 dataset verification comes right after Day 01 setup; beginner foundation notebooks (`02`, `03`) are kept as reference; `05_eda.ipynb` is the Phase 4 EDA. Later notebooks follow sequentially (preprocessing, PCA, regression, classification, clustering, comparison).

## How to run
```bash
cd /Users/addy/SunwaySem3/AI_ML/Projects/WineQualityCheck
source .venv/bin/activate
jupyter lab
```
Select kernel: **Python (wine-quality .venv)**. Start with `notebooks/00_project_setup.ipynb` and run top to bottom.

## Gated roadmap (from master prompt)
Phase 0 readiness → 1 Python/ML foundations → 2 dataset verification → 3 research design & literature → 4 EDA → 5 preprocessing → 6 PCA → 7 regression → 8 classification → 9 K-Means → 10 fair comparison → 11 `.py` scripts & tests → 12 report → 13 final audit & ZIP.

**Strict rule:** one phase at a time, show evidence, check understanding, get agreement before moving on.

## Open items
- Confirm current coursework requirements, word count, referencing style, AI-use policy and deadline with tutor.
- Verify Kaggle licence/author details before including the CSV in the ZIP.
- Later decisions (with student): duplicate handling, target framing, classification thresholds, red/white strategy.
