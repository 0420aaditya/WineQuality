# Dataset Card — Wine Quality Data Set (Red & White Wine)

**Phase 2 deliverable.** All numbers below were measured directly from the local file on 2026-12-29; source/licence details verified from the Kaggle dataset page and UCI original.

## Provenance
| Field | Value |
|---|---|
| Dataset title | Wine Quality Data Set (Red & White Wine) |
| Kaggle source | https://www.kaggle.com/datasets/ruthgn/wine-quality-data-set-red-white-wine |
| Uploader | `ruthgn` (Kaggle) |
| Original source | UCI Machine Learning Repository — Wine Quality: https://archive.ics.uci.edu/dataset/186/wine+quality |
| Combined from | UCI red (1,599) and white (4,898) wine data files |
| Domain | Portuguese *Vinho Verde* wines (red and white variants) |
| Licence | **CC BY 4.0** (Attribution 4.0 International) — redistribution permitted with attribution |
| Recommended citation | Cortez, P., Cerdeira, A., Almeida, F., Matos, T. & Reis, J. (2009). "Modeling wine preferences by data mining from physicochemical properties." *Decision Support Systems*, 47(4):547–553, Elsevier. |
| Access date | 2026-12-29 (local file present in project) |
| Not included | Grape types, wine brand, selling price (privacy/logistics reasons per dataset description) |

## Local file verification
| Property | Value |
|---|---|
| Local files | `wine-quality-white-and-red.csv` (project root) and unchanged copy `data/raw/wine-quality-white-and-red.csv` |
| Size | 390,514 bytes (390.51 kB, matches Kaggle listing) |
| SHA-256 | `40d6fed960efb06e50b34e24fc3b09de4e63d87e2167b4276b0c6597bc061f63` |
| Root copy identical to `data/raw/` | Yes (byte-for-byte) |
| Format | CSV text, comma-delimited, 1 header + 6,497 data lines |
| Rows × columns | 6,497 × 13 |
| Missing values | 0 (all columns) |
| Exact duplicate rows | 1,177 (18.10%) |
| Wine type counts | white 4,898; red 1,599 |
| Target distribution (`quality`) | 3: 30, 4: 216, 5: 2138, 6: 2836, 7: 1079, 8: 193, 9: 5 (mean 5.818, median 6, std 0.873) |

## Data dictionary
| Column | Meaning | Type | Unit | Role |
|---|---|---|---|---|
| `type` | Wine type (red / white) | categorical text | category | feature / subgroup |
| `fixed acidity` | Fixed acidity | float | g/dm³ | feature |
| `volatile acidity` | Volatile acidity (acetic acid) | float | g/dm³ | feature |
| `citric acid` | Citric acid | float | g/dm³ | feature |
| `residual sugar` | Sugar left after fermentation | float | g/dm³ | feature |
| `chlorides` | Chlorides (salt content) | float | g/dm³ | feature |
| `free sulfur dioxide` | Free SO₂ preservative | float | mg/dm³ | feature |
| `total sulfur dioxide` | Total SO₂ preservative | float | mg/dm³ | feature |
| `density` | Density | float | g/cm³ | feature |
| `pH` | Acidity/alkalinity | float | pH scale | feature |
| `sulphates` | Sulphates additive | float | g/dm³ | feature |
| `alcohol` | Alcohol by volume | float | % vol | feature |
| `quality` | Median of ≥3 expert sensory evaluations (0–10 scale) | int (ordinal) | score | **target** |

## Quality checks and considerations
- **No missing values** or non-numeric entries in numeric columns.
- **1,177 exact duplicates** — decision required before splitting to avoid train/test leakage (`docs/decision_log.md`, D004).
- **No impossible values** found (all numeric values positive; `pH` 2.72–4.01; `density` 0.987–1.039; `alcohol` 8.0–14.9; `quality` 3–9).
- **Skewed tails** in some features (e.g., `residual sugar` median 3.0, max 65.8) — investigate in EDA; do not delete automatically.
- **Class imbalance** in `quality` (5–6 dominate; 3 and 9 rare) — affects metric choice and classification design.
- **Target nature:** ordinal sensory score (human median of ≥3 evaluations), so regression treats it as numeric with caveats; any categorisation loses information and needs justification.
- **Red vs white distributions differ substantially** (e.g., sugar, sulfur dioxide), so combined vs subgroup strategy needs evidence-based decision.

## Verification against student's reservation description
- "~6,500 records": ✅ 6,497.
- "11 physicochemical features": ✅ 11 numeric features plus `type`, plus `quality` target.
- "wine quality ratings": ✅ `quality`.
