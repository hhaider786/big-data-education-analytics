# big-data-education-analytics

**KIT718: Big Data Analytics — University of Tasmania | 2024–2025**
**Muhammad Haider Mustafa | Student ID: 707660**

Analysis of global education trends using World Bank data across 60+ countries. Two-phase assignment: Phase 1 forecasts 2025 education indicators via regression; Phase 2 builds and compares classification models to predict country performance tiers.

---

## Dataset

**Source:** World Bank Education Statistics (2007–2024)

Three datasets merged across countries:

| File | Content |
|---|---|
| `Data_Education_Inputs.xlsx` | Education expenditure, teacher numbers, pupil-teacher ratios |
| `Data_Education_Outcomes.xlsx` | Completion rates, literacy rates, attainment levels |
| `Data_Education_Participation.xlsx` | Enrolment rates across education levels |

---

## Phase 1 — Forecasting 2025 Education Indicators

**Notebook:** [phase1_forecasting.ipynb](phase1_forecasting.ipynb)

### Pipeline

```
Load 3 World Bank datasets
        ↓
Merge into unified long-format DataFrame
  - Wide-to-long reshape: melt year columns (2007–2024)
  - Extract numeric year from "YYYY [YRYYYY]" column names
  - Filter invalid values (non-numeric, outside 0–100 range)
        ↓
Filter to 60 countries
        ↓
Per-country per-indicator LinearRegression
  - groupby(['Country Code', 'Series Name'])
  - Fit on years 2007–2024, predict 2025
        ↓
KNN Imputation (k=5) for missing predictions
        ↓
Output: forecasts_final2.xlsx
```

### Key implementation details

- `reshape_years()` — generic melt function handling World Bank's wide format, coerces `".."` missing markers to NaN
- `is_country()` — filters out aggregate rows (World, OECD, Income groups, etc.)
- Forecasts computed via `groupby().apply()` with inline `LinearRegression`
- KNN imputer fills countries where regression couldn't run (insufficient data)

---

## Phase 2 — Classification of Country Education Performance

**Notebook:** [phase2_classification.ipynb](phase2_classification.ipynb)

### Problem

Classify countries into 4 performance tiers based on 2024 education indicators:

| Label | School Completion Rate |
|---|---|
| **Green** | ≥ 95% |
| **Yellow** | ≥ 80% |
| **Orange** | ≥ 60% |
| **Red** | < 60% |

### Pipeline

```
Load & merge 2024 data from all 3 datasets
        ↓
KNN Imputation (k=5) for missing values
        ↓
Select top 60 countries by data completeness
        ↓
Label assignment from completion rate column
        ↓
Feature selection: drop columns with >50% missing
        ↓
StandardScaler normalisation
        ↓
80/20 train-test split (random_state=42)
        ↓
Train 3 classifiers:
  ├── Decision Tree (max_depth=5, min_samples_leaf=2)
  ├── Random Forest (30 trees, max_depth=5, min_samples_leaf=2)
  └── Logistic Regression (max_iter=200)
        ↓
Evaluate: Accuracy · Precision · Recall · F1 (weighted)
        ↓
Best model by F1 → predict 2025 labels for 30 countries
        ↓
Output: predictions_2025.csv · model_comparison.png
```

### Classifiers

| Model | Params |
|---|---|
| Decision Tree | max_depth=5, min_samples_leaf=2, random_state=42 |
| Random Forest | n_estimators=30, max_depth=5, min_samples_leaf=2, random_state=42 |
| Logistic Regression | max_iter=200, random_state=42 |

All metrics computed with `average='weighted'` to handle class imbalance across the 4 tiers.

---

## Tech Stack

| Category | Tools |
|---|---|
| **Data** | pandas, NumPy, openpyxl |
| **ML** | scikit-learn (LinearRegression, DecisionTree, RandomForest, LogisticRegression, KNNImputer, StandardScaler) |
| **Visualisation** | Matplotlib, Seaborn |

---

## Skills Demonstrated

- Multi-source dataset integration and wide-to-long reshaping
- Handling real-world missing data (World Bank `".."` markers) with KNN imputation
- Time-series forecasting with per-group linear regression
- Multi-class classification pipeline with feature selection and scaling
- Model comparison across accuracy, precision, recall, and F1

---

## Course Context

| Field | Details |
|---|---|
| **Course** | KIT718: Big Data Analytics |
| **Institution** | University of Tasmania, Hobart |
| **Year** | 2024–2025 |
| **Student ID** | 707660 |
