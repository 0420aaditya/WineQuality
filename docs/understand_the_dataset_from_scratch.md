# Understanding `wine-quality-white-and-red.csv` From Scratch

A gentle, plain-English guide for a complete beginner. No prior data science knowledge needed.

> **File status:** `wine-quality-white-and-red.csv` is present in the project root and copied unchanged to `data/raw/`. All numbers below were re-verified directly from the file on Dec 29 (6497 rows, 13 columns, 0 missing values, 1177 duplicate rows).

---

## Step 1: What is a "dataset"?

A **dataset** is just a collection of information organised in a table — very much like an Excel or Google Sheets spreadsheet.

- Each **row** = one thing we recorded information about.  
  Here, **one row = one wine sample** (one bottle/batch of wine that was tested).
- Each **column** = one type of information recorded for every wine.  
  Here, columns are things like "how much alcohol", "how acidic", "what type of wine", and "what score did tasters give it".

A **CSV file** (`.csv`) is a plain-text spreadsheet: values are separated by commas. The first line is the header (column names); every line after that is one wine.

The first two lines of our file looked like this:

```text
type,fixed acidity,volatile acidity,citric acid,residual sugar,chlorides,free sulfur dioxide,total sulfur dioxide,density,pH,sulphates,alcohol,quality
white,7,0.27,0.36,20.7,0.045,45,170,1.001,3,0.45,8.8,6
```

That second line is **one single white wine** with 13 pieces of information about it.

---

## Step 2: Look at one wine, column by column

Here is that first row rewritten as a readable list:

| Column (what it is) | Value for this wine | Plain meaning |
|---|---:|---|
| `type` | `white` | Is it red wine or white wine? |
| `fixed acidity` | 7 | Amount of stable acids (affects taste/structure) |
| `volatile acidity` | 0.27 | Amount of volatile acids (too much = vinegar-like smell) |
| `citric acid` | 0.36 | Citric acid (adds freshness) |
| `residual sugar` | 20.7 | Sugar left over after fermentation (sweetness) |
| `chlorides` | 0.045 | Salt-like compounds |
| `free sulfur dioxide` | 45 | Free SO2 (preservative) |
| `total sulfur dioxide` | 170 | Total SO2 (free + bound) |
| `density` | 1.001 | How heavy the liquid is (linked to sugar/alcohol) |
| `pH` | 3 | How acidic (low pH = more acidic) |
| `sulphates` | 0.45 | Sulphates (additive, can relate to aroma) |
| `alcohol` | 8.8 | Alcohol percentage |
| `quality` | **6** | **The taste score given by human tasters** |

**Think of it like a medical check-up for wine:** the first 12 columns are the lab test results; `quality` is the final grade from a tasting panel.

---

## Step 3: What is the "target"?

In machine learning, we usually pick **one column to predict** and call it the **target** (or label). All the other columns become **inputs** (also called features/predictors).

For this project, the natural target is `quality`:

- **Inputs (features):** `type` + the 11 lab measurements
- **Target (answer):** `quality`

**The question we want to answer:**

> "If I only know a wine's chemistry (and whether it's red or white), can I estimate the quality score that human tasters would give it?"

This is useful because lab tests are cheap and fast, while expert tasting is slow and expensive — *but* we must be careful: chemistry does not fully capture taste, so our predictions will be imperfect. That's expected and worth discussing honestly.

---

## Step 4: What does the whole table look like?

From our earlier inspection of the file:

- **6497 rows** (6497 wine samples)
- **13 columns** (1 type + 11 measurements + 1 quality score)
- **4898 white wines** and **1599 red wines**
- **0 missing/blank values** (every wine has all 13 values)
- **1177 duplicate rows** (identical rows appear more than once)
- Quality scores range from **3 to 9** (no 0, 1, 2, or 10 in this file)

Quality score counts (how many wines got each grade):

| Quality score | Number of wines |
|---:|---:|
| 3 | 30 |
| 4 | 216 |
| 5 | 2138 |
| 6 | 2836 |
| 7 | 1079 |
| 8 | 193 |
| 9 | 5 |

**Notice:** most wines are rated 5 or 6. Only a handful are 3, 8, or 9. This unevenness is called **class imbalance**, and it matters later when we judge models (predicting "6" for everything would already be right ~44% of the time, without learning anything useful!).

---

## Step 5: What patterns did we already see?

From simple averages and correlations in the earlier EDA:

- **Alcohol** tends to be higher in better-rated wines (positive association).
- **Volatile acidity** tends to be lower in better-rated wines (negative association — too much vinegar taste is bad).
- **Red and white wines differ a lot** (e.g., white wines usually have much more residual sugar and total sulfur dioxide). So `type` carries real information.
- Some measurements move together (e.g., density and alcohol), which matters for some models.

**Very important caution:** these are *associations*, not proof of cause. Higher alcohol doesn't automatically *cause* a better score; both may be linked to winemaking style or grape ripeness.

---

## Step 6: Why are duplicates and imbalance a big deal?

### Duplicates (1177 identical rows)
If the same wine row appears in both our training data and our test data, the model could "remember" it and score well on the test set without truly generalising. That is **data leakage** (an unfair advantage). So before splitting the data, we usually remove exact duplicates — or justify keeping them if they are genuinely separate measurements.

### Imbalance (mostly 5s and 6s)
If we build a classifier, accuracy alone can mislead. We also look at **per-score performance**, confusion matrices, precision/recall/F1, and compare against a simple baseline that always guesses the most common score.

### `quality` is a score, not a perfectly continuous number
Scores are whole numbers from 3 to 9 (ordinal: 7 > 6 > 5, but the gap between 5 and 6 isn't necessarily the same as between 8 and 9). So:
- Treating it as a **regression** target (predict a number) is defensible *with limitations*.
- Treating it as a **classification** target (predict a category) is also defensible, but rare scores are hard to learn.
- Grouping scores into broad bands (e.g., low / medium / high) is possible, but only with clearly stated, justified boundaries.

---

## Step 7: What will we actually do with this dataset? (The project roadmap)

In plain language, the semester project will:

1. **Learn Python basics** (`02_python_fundamentals.ipynb`) — variables, lists, functions.
2. **Learn the data tools** (`03_python_data_science_tools.ipynb`) — load the CSV, inspect, plot.
3. **Understand the dataset (EDA)** (`04_dataset_understanding_and_eda.ipynb`) — what we just described, with charts.
4. **Prepare the data cleanly** — handle duplicates, split into train/validation/test *before* scaling/encoding so nothing leaks.
5. **PCA** — compress the 11 measurements into a few "summary axes" to visualise and test whether simplification helps.
6. **Linear Regression** — try to predict the numeric quality score, check errors in score units.
7. **Classification models** (Decision Tree, SVM, small Neural Network) — try to predict quality categories, compare fairly.
8. **K-Means clustering** — see if wines naturally form groups based only on their chemistry (no scores used).
9. **Compare and conclude** — state what works, what doesn't, and why, without overclaiming.

---

## Step 8: Mini glossary

| Term | Simple meaning |
|---|---|
| Row / observation | One wine sample |
| Column / feature / predictor | One measurement about the wine (used as input) |
| Target / label | The column we want to predict (`quality`) |
| CSV | Plain-text spreadsheet with comma-separated values |
| Missing value | Blank cell (none in this file) |
| Duplicate row | An exact copy of another row (1177 here) |
| Imbalance | Some scores are much more common than others |
| EDA | Exploratory Data Analysis — looking at data before modelling |
| Leakage | Letting the model see test/answer information too early |
| Train / validation / test | Data to learn from / to tune on / final untouched exam |
| Correlation | Two things move together (not necessarily cause and effect) |

---

## Step 9: Quick check (try answering these)

1. How many wines (rows) are in this file, and how many columns?  
   *Answer: 6497 rows, 13 columns.*
2. Which column is the most natural target, and why?  
   *Answer: `quality`, because it's the human taste grade we'd like to predict from the chemistry.*
3. What is one input feature, and what does it measure?  
   *Answer: e.g. `alcohol` measures alcohol percentage; `volatile acidity` measures acids that can taste vinegary.*
4. Why do the 1177 duplicate rows matter?  
   *Answer: if copies land in both train and test sets, evaluation becomes unfairly optimistic.*
5. Why is accuracy alone not enough for this dataset?  
   *Answer: because ~44% of wines are quality 6; always guessing 6 looks "good" but learns nothing.*

---

## What we need next

1. **Start with the hands-on notebook:** `notebooks/00_project_setup.ipynb` (runs top-to-bottom on the real CSV, with outputs already saved).
2. Confirm the official **source/licence** if you have it (otherwise we keep it marked "unconfirmed").
3. Once you're comfortable with the basics above, tell me to continue with the modelling decisions (target framing and duplicate handling), and we'll proceed to Phase 4.
