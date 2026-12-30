# Data Dictionary (Draft)

**Dataset file (confirmed by student):** `data/raw/wine-quality-white-and-red.csv`  
**Rows:** 6497 (as inspected) | **Columns:** 13  
**Missing values:** 0 (total) | **Exact duplicate rows:** 1177

> Note: Column meanings/units are drafted from common Wine Quality dataset conventions. Confirm against the official dataset source/licence before final submission.

| Column | Meaning (draft) | Type | Unit (expected) | Role (proposed) | Notes |
|---|---|---|---:|---|---|
| `type` | Wine type | categorical (`red`/`white`) | category | predictor / grouping variable | Class balance: white 4898, red 1599 |
| `fixed acidity` | Fixed acidity | float | g/dm^3 | predictor |  |
| `volatile acidity` | Volatile acidity (acetic acid) | float | g/dm^3 | predictor |  |
| `citric acid` | Citric acid | float | g/dm^3 | predictor |  |
| `residual sugar` | Residual sugar | float | g/dm^3 | predictor |  |
| `chlorides` | Chlorides (salt) | float | g/dm^3 | predictor |  |
| `free sulfur dioxide` | Free sulfur dioxide | float | mg/dm^3 | predictor |  |
| `total sulfur dioxide` | Total sulfur dioxide | float | mg/dm^3 | predictor |  |
| `density` | Density | float | g/cm^3 (approx.) | predictor |  |
| `pH` | pH | float | pH scale | predictor |  |
| `sulphates` | Sulphates | float | g/dm^3 | predictor |  |
| `alcohol` | Alcohol | float | % vol | predictor |  |
| `quality` | Sensory quality score | int (ordinal/discrete) | score (observed 3-9) | candidate target | Imbalanced; no 0-2,10 observed |

## Decisions to confirm
- Primary target: `quality` (recommended) or `type`.
- Regression framing: treat `quality` as numeric score (with limitations) vs classification only.
- Classification framing: multiclass (3-9) and/or binned labels (requires approved bins).
- Duplicate handling: drop exact duplicates before split (recommended) or keep with justification.
- Official source/licence citation.
