# Research Plan (Phase 3 — Design Before Modelling)

**Status:** Draft for student approval (Gate 3). No models have been fitted yet.  
**Dataset:** `wine-quality-white-and-red.csv` (verified Phase 2; CC BY 4.0; Cortez et al., 2009).  
**Literature:** `docs/literature_review_notes.md`.

---

## 1. Aim
To investigate how effectively routine physicochemical laboratory measurements can predict the expert sensory quality score of Portuguese *Vinho Verde* wines, and to compare regression, classification and unsupervised approaches in terms of predictive performance, interpretability and limitations.

## 2. Primary research question
> **How accurately can physicochemical measurements (and wine type) predict the expert quality rating of red and white wines, and how do linear regression, classification (Decision Tree, SVM, Neural Network) and unsupervised analysis (PCA, K-Means) compare under a fair, leakage-free evaluation design?**

## 3. Secondary questions
1. **Red/white effect:** Do red and white wines differ enough that including `type` (and/or analysing subgroups) changes predictive performance or interpretation?
2. **Dimensionality reduction:** How much variance do the 11 numeric measurements retain in a small number of principal components, and does PCA improve, harm or merely simplify downstream prediction?
3. **Unsupervised structure:** Do wines form natural groups from physicochemical measurements alone, and how do those groups relate to `quality` *after* clustering (descriptive only)?

## 4. Measurable objectives
1. Build a verified dataset profile and data dictionary (✅ done, Phase 2).
2. Conduct EDA on distributions, red/white differences, relationships, outliers and imbalance (Phase 4).
3. Design a reproducible, leakage-safe preprocessing pipeline with an untouched final test set (Phase 5).
4. Apply PCA with justified component count and interpretation (Phase 6).
5. Train and evaluate a Linear Regression baseline and model, reporting MAE, RMSE, R² and ±1-grade tolerance accuracy (Phase 7).
6. Train and compare Decision Tree, SVM and a small Neural Network for classification, reporting baseline + per-class precision/recall/F1, macro-F1, balanced accuracy and confusion matrices (Phase 8).
7. Apply K-Means without using `quality` in fitting, evaluate cluster structure and profile clusters (Phase 9).
8. Compare all approaches fairly against baselines, discuss trade-offs and limitations, and produce runnable `.py` scripts and the report (Phases 10–12).

## 5. Target, features and problem framing

### Features (12 inputs)
`type` (categorical → one-hot encoded) + 11 numeric physicochemical measurements: `fixed acidity`, `volatile acidity`, `citric acid`, `residual sugar`, `chlorides`, `free sulfur dioxide`, `total sulfur dioxide`, `density`, `pH`, `sulphates`, `alcohol`.

### Target: `quality`
Expert sensory score, median of ≥3 blind evaluations on a 0–10 scale; observed **3–9** in this file; ordinal and imbalanced (5–6 dominate).

### Framing A — Regression (primary supervised framing) ✅ proposed
- Predict `quality` as an ordered numerical score.
- **Justification:** Cortez et al. (2009) used regression on this exact data because it preserves grade ordering (an error of 1 point is smaller than an error of 4). Interpret errors in real score units.
- **Limitation:** scores are discrete/ordinal human ratings, not continuous physical quantities; a linear model may be too rigid.

### Framing B — Classification (declared methods need a categorical target) ⚠️ needs student approval
Two candidate framings, **not yet chosen**:
- **Option B1 (recommended): Multiclass as-is (3–9).** No arbitrary thresholds and no information loss. Rare classes (3, 9) will have few samples, so per-class metrics and a majority-class baseline are essential.
- **Option B2: Literature-based binary (`quality >= 7` = "high quality", else "not high").** Used by Jain et al. (2023), easier to interpret, but collapses 7 classes into 2 and loses information; sensitivity analysis only if approved.
- **Not proposed:** arbitrary "low/medium/high" bins without domain justification.

## 6. Red/white strategy ⚠️ needs student approval
**Proposal:** Combined dataset including `type` as a feature, **plus** red/white subgroup comparison in EDA and (where sample sizes allow) final error analysis.  
**Justification:** Cortez et al. (2009) analysed red and white separately due to substantially different taste profiles; our Phase 2 counts (4898 white vs 1599 red) and distributions support treating `type` as informative. Combining with an explicit `type` indicator keeps statistical power while allowing subgroup checks.

## 7. Duplicate strategy ⚠️ needs student approval
**Proposal:** Remove the **1177 exact duplicate rows before splitting** (D004).  
**Justification:** identical rows in both training and test allow memorisation (data leakage), inflating test scores. If time permits, run a sensitivity check documenting the effect of keeping duplicates with group-aware splitting.

## 8. Evaluation design (defined BEFORE fitting any model)
- **Seed:** `RANDOM_STATE = 42`, recorded in all notebooks/scripts.
- **Split:** after duplicate handling, stratified **80% train / 20% test** on `quality`; test set **never** used for tuning, feature selection or model choice. Rare classes (3, 9) explicitly checked for small test counts.
- **Validation:** 5-fold stratified cross-validation **on training data only** for hyperparameter selection; limited, justified parameter grids.
- **Leakage prevention:** all learned transformations (imputation, standardisation, one-hot encoding, PCA) fitted inside `Pipeline` / `ColumnTransformer` on training folds only (`fit` on train, `transform` on validation/test).
- **Regression metrics:** MAE (average absolute error in score points), RMSE (penalises large mistakes more), R² (vs mean baseline), and ±1-grade tolerance accuracy (descriptive, following Cortez et al., 2009). Baseline = training mean predictor.
- **Classification metrics:** majority-class baseline; accuracy (reported but not relied on alone), balanced accuracy, macro-F1, weighted-F1, per-class precision/recall/F1, and confusion matrix.
- **Clustering:** no `quality` in fitting; elbow/inertia + silhouette to explore plausible K; cluster sizes and original-unit centroid profiles; post-hoc comparison with `quality` clearly labelled descriptive.
- **PCA:** fitted on scaled training data only; explained/cumulative variance, loadings, 2-component plot; compare same downstream model with vs without PCA on identical splits.

## 9. Suitability of declared methods
| Method | Role | Suitable? | Notes |
|---|---|---|---|
| EDA | Understanding | Yes | Distributions, imbalance, red/white, correlations; no causal claims |
| PCA | Dimensionality reduction / visualisation | Yes | Numeric features, standardised, fitted on training only; interpretability trade-off |
| Linear Regression | Numerical `quality` prediction | Yes (with caveats) | Ordinal discrete target; check residuals and assumptions |
| Decision Tree | Classification | Yes | Interpretable rules; tune depth/leaf size to limit overfitting |
| SVM | Classification | Yes | Needs scaling; compare kernels; computational cost noted |
| Neural Network | Classification | Yes (small MLP) | Small network with early stopping/regularisation; no unnecessary complexity; no TensorFlow required |
| K-Means | Clustering | Yes | Unsupervised; scaled inputs; `quality` excluded from fitting |

## 10. Scope, ethics and limitations
- Predictive associations **do not prove chemical causation**.
- Sensory labels are subjective (median of ≥3 tasters); inter-taster disagreement is not recorded.
- Single region/variety (*Vinho Verde*, Portugal); no grape, brand or price variables → limited generalisability.
- Class imbalance and rare extreme scores limit reliable per-class conclusions.
- Duplicate rows and small classes require careful split choices.
- AI assistance must be acknowledged according to current BCU policy (to confirm with tutor).

## 11. Gate 3 knowledge check (for student)
1. Why is regression defensible for `quality`, and what is its main limitation?
2. Why do we prefer multiclass classification (or a literature-based binary check) over invented "low/medium/high" bins?
3. Why must `quality` be excluded when fitting K-Means?
4. Name two metrics that guard against being misled by class imbalance.
