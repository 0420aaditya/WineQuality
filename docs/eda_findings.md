# EDA Findings (Phase 4)

**Source:** `notebooks/05_eda.ipynb` (executed top-to-bottom with saved outputs).  
**Data:** `data/raw/wine-quality-white-and-red.csv` — 6,497 rows × 13 columns; raw file **unchanged**.  
**Saved evidence:** `outputs/figures/fig01`–`fig06` (.png), `outputs/tables/table01`–`table08` (.csv).  
**Ground rule:** associations only — **correlation is not causation**. No rows deleted in EDA.

---

## 1. Target (`quality`) and class imbalance — Figure 1, Table 2
| Grade | Count | Share |
|---:|---:|---:|
| 3 | 30 | 0.46% |
| 4 | 216 | 3.32% |
| 5 | 2,138 | 32.91% |
| 6 | 2,836 | 43.65% |
| 7 | 1,079 | 16.61% |
| 8 | 193 | 2.97% |
| 9 | 5 | 0.08% |

Mean 5.818, median 6, std 0.873. **5 and 6 together = 76.56%** of wines; grades 3 and 9 are very rare.  
**Implication:** accuracy alone is misleading (always guessing 6 gets ~43.65%); use stratified splits and balanced accuracy / macro-F1 / per-class metrics (Phase 3, D007).

## 2. Feature distributions and skew — Figure 2, Tables 1 & 3
Skewness (descending): `chlorides` 5.400, `sulphates` 1.797, `fixed acidity` 1.723, `volatile acidity` 1.495, `residual sugar` 1.435, `free sulfur dioxide` 1.220; `total sulfur dioxide` ≈ symmetric (-0.001).  
Most features are right-skewed with long upper tails.  
**Implication:** report median alongside mean; scale all numeric features inside pipelines; test log transformation of skewed inputs in Phase 5 (fit on training folds only).

## 3. Outlier inspection — Figure 3, Table 4
Points beyond 1.5×IQR (candidates, **not** deleted): `citric acid` 509 (7.83%), `volatile acidity` 377 (5.80%), `fixed acidity` 357 (5.49%), `chlorides` 286 (4.40%), `sulphates` 191 (2.94%), `residual sugar` 118 (1.82%).  
Given wine chemistry (naturally sweet or highly sulfured wines), these are plausibly genuine rare samples rather than typos.  
**Implication:** do not delete automatically; use robust/scaled models and, if needed, a sensitivity check on transformation instead of row removal.

## 4. Red vs white — Figure 4, Table 5
| Mean | Red (1,599) | White (4,898) |
|---|---:|---:|
| residual sugar | 2.54 | 6.39 |
| total sulfur dioxide | 46.47 | 138.36 |
| volatile acidity | 0.53 | 0.28 |
| alcohol | 10.42 | 10.51 |
| quality | 5.64 | 5.88 |

KDE plots show clearly different distributions, especially in residual sugar and total sulfur dioxide.  
**Implication:** supports keeping `type` as a one-hot encoded predictor and checking red/white subgroups later (D006); consistent with Cortez et al. (2009) analysing the two types separately.

## 5. Feature–quality relationships — Figure 5, Tables 6 & 7
Pearson correlation with `quality`:
- strongest positive: `alcohol` **+0.444**, `citric acid` +0.086, `free sulfur dioxide` +0.055, `sulphates` +0.038
- strongest negative: `density` **-0.306**, `volatile acidity` **-0.266**, `chlorides` -0.201, `fixed acidity` -0.077

Mean alcohol rises across grades while volatile acidity tends to fall — consistent with Cortez et al. (2009) and Jain et al. (2023). Large overlap between grade boxplots shows chemistry alone cannot perfectly predict human taste.  
**Implication:** associations only, **no causal claim** (e.g. alcohol and quality may both reflect grape ripeness).

## 6. Correlations among inputs (multicollinearity) — Figure 6, Table 8
Input pairs with |r| ≥ 0.4:
| Pair | r |
|---|---:|
| free sulfur dioxide – total sulfur dioxide | +0.721 |
| density – alcohol | -0.687 |
| residual sugar – density | +0.553 |
| residual sugar – total sulfur dioxide | +0.495 |
| fixed acidity – density | +0.459 |
| volatile acidity – total sulfur dioxide | -0.414 |
| residual sugar – free sulfur dioxide | +0.403 |

**Implication:** overlapping information can destabilise individual linear regression coefficients; motivates testing PCA (Phase 6). It does not automatically mean a feature is useless in a nonlinear model.

## 7. Duplicates
1,177 exact duplicate rows (18.10%), confirmed again in EDA. Per D004, these are dropped on the **working copy before splitting** in Phase 5; raw CSV stays untouched.

---

## EDA → decisions map (carried into Phase 5)
| Finding | Decision |
|---|---|
| 0 missing values | No imputation needed; keep a pipeline assertion for robustness |
| 1,177 exact duplicates | Drop before splitting on working data (D004); raw unchanged |
| Imbalanced `quality` | Stratified split; imbalance-resistant metrics (D007) |
| Different scales + skew | Standardisation inside pipelines; evaluate log transform on train only |
| Red/white chemistry differs | One-hot encode `type`; subgroup error analysis (D006) |
| Correlated inputs | Expect linear multicollinearity; test PCA (Phase 6) |
| Extreme tail values | Do not delete; check robustness later |
| Alcohol ↑, volatile acidity ↓ with quality | Motivation for models; no causal claims |

## Gate 4 knowledge check (student teach-back)
1. Why don't we delete outlying wines immediately after seeing boxplots?
2. What does the correlation matrix tell us that a single feature–quality correlation does not?
3. Why does imbalance in `quality` change how we evaluate classifiers?
