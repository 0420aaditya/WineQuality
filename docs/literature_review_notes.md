# Literature Review Notes (Phase 3)

All entries below were verified online during Phase 3 (2026-12-29). No invented citations. Each note records: research question/aim, data, method, findings, limitations, and relevance to our project.

---

## Source 1 — Cortez, Cerdeira, Almeida, Matos & Reis (2009)
**Title:** "Modeling wine preferences by data mining from physicochemical properties"  
**Journal:** *Decision Support Systems*, 47(4):547–553 (Elsevier)  
**DOI:** https://doi.org/10.1016/j.dss.2009.05.016

- **Question/aim:** Can human wine taste preferences be predicted from objective analytical tests available at wine certification?
- **Data:** The *exact* source of our dataset — 4,898 white + 1,599 red Portuguese *Vinho Verde* samples collected May 2004–Feb 2007 at the official certification entity (CVRVV); quality = median of ≥3 blind expert evaluations on a 0–10 scale.
- **Method:** Regression (multiple regression, neural network, SVM) with simultaneous variable/model selection; red and white analysed **separately** because their tastes differ; error **tolerance** concept (T = 0.5 exact rounded class; T = 1.0 within one adjacent grade).
- **Findings:** SVM outperformed multiple regression and neural networks. At T = 0.5: 62.4% (red) / 64.6% (white); at T = 1.0: 89.0% (red) / 86.8% (white). Most physicochemical tests were relevant (only 0.9–1.8 inputs deleted on average). SVM was the most computationally expensive.
- **Limitations:** Single region/variety; subjective sensory labels; no grape/brand/price; SVM sensitivity analysis used for importance (not causal).
- **Relevance:** Foundational. Justifies treating `quality` as an **ordered numeric** target (regression preserves grade order), motivates ±1-grade tolerance analysis, provides a benchmark for our own results, and warns that red/white distributions differ.

## Source 2 — Larkin & McManus (2020)
**Title:** "An analytical toast to wine: Using stacked generalization to predict wine preference"  
**Journal:** *Statistical Analysis and Data Mining: The ASA Data Science Journal*, 13(5):451–464  
**DOI:** https://doi.org/10.1002/sam.11474

- **Question/aim:** Can ensemble (stacked generalisation) models improve prediction of wine quality from physicochemical properties compared with the Cortez et al. (2009) approach?
- **Data:** Wine physicochemical datasets (motivated by Cortez et al.).
- **Method:** Stacked generalisation ensemble with a variable importance strategy.
- **Findings:** Reported improved predictive performance over several individual models, including the one recommended by Cortez et al.; variable importance aids interpretability.
- **Limitations:** Ensembles trade interpretability for performance; taste remains subjective.
- **Relevance:** Shows why model choice should weigh **interpretability as well as score**, and why ensemble methods are a plausible future extension (not required for our declared methods).

## Source 3 — Jain, Kaushik, Gupta, Mahajan & Kadry (2023)
**Title:** "Machine learning-based predictive modelling for the enhancement of wine quality"  
**Journal:** *Scientific Reports*, 13:17042  
**DOI:** https://doi.org/10.1038/s41598-023-44111-9 (Open Access, CC BY 4.0)

- **Question/aim:** Compare tree-based classifiers for red wine quality and identify the most influential features.
- **Data:** UCI **red** wine only (1,599 rows, 11 features); converted to **binary** classification (`quality >= 7` = "good", else "bad").
- **Method:** Decision Tree, Random Forest, AdaBoost, Gradient Boost, XGBoost; standardization; duplicate removal; feature importance and permutation importance; 80/20 split.
- **Findings:** Reported 100% accuracy in one configuration, but later tuned/calibrated RF results were ~73–76% on holdout/validation splits; top features consistently **alcohol, sulphates, volatile acidity** (and density/pH).
- **Limitations / critical lesson:** Red-only data; binary threshold is a design choice that loses information; **perfect 100% claims alongside 73–76% holdout results illustrate why evaluation design must be scrutinised** (overfitting, tuning/validation discipline). Do not treat their 100% figure as a benchmark for our multiclass task.
- **Relevance:** Provides a documented example of a literature-based binary threshold (`quality >= 7`) if we later run a sensitivity analysis, identifies features consistent with our EDA, and serves as a caution about accuracy reporting and leakage.

## Source 4 — Dataset documentation (primary source)
- Kaggle dataset page: https://www.kaggle.com/datasets/ruthgn/wine-quality-data-set-red-white-wine (`ruthgn`; CC BY 4.0)
- UCI Machine Learning Repository: https://archive.ics.uci.edu/dataset/186/wine+quality (CC BY 4.0)
- **Use:** Dataset provenance, units/definitions, sample counts (1,599 red + 4,898 white), target definition (median of ≥3 expert evaluations, 0–10), and attribution requirements.

---

## Synthesis for our project design
1. **Regression is defensible and literature-supported** (Cortez et al., 2009): `quality` is an ordered score; predicting 4 when the true score is 3 is better than predicting 7.
2. **Classification adds value but needs explicit framing**: multiclass (3–9) preserves more information; binary `>=7` is used in literature (Jain et al., 2023) but loses information. Any thresholds must be justified and approved, not arbitrary.
3. **Red/white differences are documented** (Cortez et al., 2009 analysed separately): our combined dataset should include `type` as a feature and compare red/white subgroups.
4. **Evaluation must be leak-free and honest**: deduplicate before splitting, isolate the test set, use CV on training data only, report per-class metrics and baselines. Perfect scores in published work warrant scepticism.
5. **Expected strongest signals:** alcohol, volatile acidity, sulphates, sulfur dioxide — consistent across Cortez et al. (2009) and Jain et al. (2023), and matching our Phase 2/EDA observations (associations, not causes).
