# Financial Resilience Map: Predicting Household Financial Fragility with Calibrated, Explainable Models

A Break Through Tech AI Studio project (Fall 2026) built with Thrivent. We use the Federal Reserve's 2025 Survey of Household Economics and Decisionmaking (SHED) to predict which U.S. households could not cover a $400 emergency expense with cash, to check how far those predictions can be trusted, and to explain what drives them.

> **Scope:** This project describes population patterns. It does not score people. It uses no Thrivent data or systems, and nothing in it reflects Thrivent products, practices, or positions. All data is public-use microdata from the Federal Reserve Board.

---

### 👥 **Team Members**

**Example:**

| Name             | GitHub Handle | Contribution                                                             |
|------------------|---------------|--------------------------------------------------------------------------|
| Agnes Nguyen    | @agnes-ngu | Data preprocessing & exploration, feature engineering, application deployment, overall project coordination          |
| Alexis DaCosta   | @alexie-louise   | Model creation, exploratory data analysis (EDA), dataset documentation |
| Siya    | @siyadeshmukh4  | Model creation, feature engineering, data validation   |
| Shrinidh Tanthullu    | @shri0527      | Data Validation, Model Creation, Model Comparsion  |
|Phuntsok gyaltsen | @ phuntsok-lab| Model creation, model evaluation, performance analysis, results interpretation  |
|Ifunanya Okafor  |@nanYalfu  |Data documentation, data validation, model creation, overall project coordination|

---

## 🎯 **Project Highlights**

- Reproduced the Federal Reserve's published headline figure (63% of adults could cover a $400 emergency with cash or its equivalent) at **63.14%**, an absolute error of 0.14 percentage points against a declared tolerance of ±0.5. The unweighted estimate was 64.93%, which shows why survey weights are required.
- Built survey-weighted logistic regression, random forest, and XGBoost models that predict financial fragility with **ROC AUC ≈ 0.90, PR AUC ≈ 0.83, and Brier score ≈ 0.12** on a held-out test set. All three models far outperform the majority-class baseline (ROC AUC 0.50, Brier 0.37).
- Confirmed that the predicted probabilities are well calibrated, so a predicted 30% risk corresponds to roughly 30% of similar households being fragile.
- Recommended **logistic regression** as the primary model. It matches the best performance and its coefficients are directly interpretable, which suits the project's goal of decision support a non-technical person can understand.
- Found three stable household segments with K-prototypes (bootstrap mean Adjusted Rand Index 0.966). They differ sharply in fragility even though the clustering never saw the target.

---

## 👩🏽‍💻 **Setup and Installation**

**Clone the repository**

```bash
git clone https://github.com/Break-Through-Tech/Thrivent-1B-financial-resilience-map.git
cd Thrivent-1B-financial-resilience-map
```

**Create a virtual environment and install dependencies**

```bash
python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS / Linux
source .venv/bin/activate

pip install -r requirements.txt
```

**Get the data**

The 2025 SHED public-use file is included in `data/` (`data/raw/SHED 2025 CSV Raw.csv`, plus the original CSV and Stata zips). It can also be downloaded from the [Federal Reserve SHED data page](https://www.federalreserve.gov/consumerscommunities/shed_data.htm).

**Run the notebooks**

```bash
jupyter notebook
```

Run the notebooks in `notebooks/` in numerical order. `03_preprocessing` writes the shared train/test split (`outputs/tables/train_test_split.csv`) that every later notebook uses.

| Notebook | Purpose |
|---|---|
| `01_data_understanding.ipynb` | First look at the 2025 SHED file, its structure and skip logic |
| `02_replication.ipynb` | Reproduces the Fed's published $400 emergency-expense estimate |
| `03_preprocessing.ipynb` | Defines the target, removes leakage and imputation flags, and builds the train/test split |
| `04_logistic_baseline.ipynb` | Baselines and the survey-weighted logistic regression model |
| `05_gradient_boosting.ipynb` | Default and tuned XGBoost, compared with logistic regression |
| `06_segmentation.ipynb` | K-prototypes household segments, bootstrap stability, and a demographic audit |
| `07_model_comparison.ipynb` | Logistic regression vs. random forest vs. XGBoost, with calibration |

**Make your first contribution**

- Create your own branch: `git checkout -b your-name-feature`
- Make a small change and commit it: `git commit -m "Describe your change"`
- Push your branch: `git push -u origin your-name-feature`
- Open a Pull Request against `main` on GitHub

---

## 🏗️ **Project Overview**

- **Program context:** This project is part of the Break Through Tech AI Studio (Fall 2026 cohort), which pairs student teams with industry partners on real-world machine learning challenges.

- **Team structure and guidance:** Our team works under the mentorship of our Challenge Advisor, Nathan Rickert (Thrivent), and our Break Through Tech AI Studio Coach, Julio Contreras.

- **The problem:** Financial-services organizations, community lenders, credit unions, financial-education nonprofits, and public agencies all ask the same question: which households are financially fragile, and what drives that fragility? A credit score measures how reliably someone has repaid debt, which is not the same as resilience. A household can have excellent credit and no cushion. Resilience is about what happens when something goes wrong: the car breaks down, work hours get cut, or a medical bill arrives.

- **Our objective:** Move from the Fed's headline number to a model that predicts which households are fragile, an honest account of how well that model works, and a plain-language explanation of each prediction. The deliverable is **decision support for a human, not an automated decision**. The model must not be used to rank individuals for outreach, recommend products, or make underwriting or eligibility decisions.

- **Program alignment:** The work follows an industry-style progression: a survey-weighted data pipeline and replication of a published estimate, then predictive modeling, probability calibration, mixed-data segmentation, and explainable AI.

---

## 📊 **Data Exploration**

**Dataset**

- **Source:** [Survey of Household Economics and Decisionmaking (SHED) 2025](https://www.federalreserve.gov/consumerscommunities/shed_data.htm), Board of Governors of the Federal Reserve System
- **Format:** CSV and Stata (.dta), with a PDF codebook
- **Size:** 12,934 respondents × 815 columns, one row per respondent (`shedid`)
- **Type:** Mostly categorical survey responses stored as readable labels (for example `Yes` / `No`), plus demographic variables with a `pp` prefix

**Target variable**

`pay_casheqv`: whether the respondent could cover a $400 emergency expense using cash or its equivalent.

- `1` = financially fragile (could **not** cover it), 35.1% of respondents unweighted
- `0` = financially resilient on this measure

**Preprocessing**

- **Survey weights:** `weight` is used in all training and evaluation so results reflect the U.S. adult population rather than the survey panel's makeup. It is proportional to `weight_pop`, so both give identical percentages.
- **Imputation flags removed:** 357 `_iflag` columns were dropped from the predictors to prevent leakage.
- **Leakage removed:** respondent IDs and the direct target variables (`EF3_a`–`EF3_h`) were removed, leaving 444 candidate predictors (417 categorical, 27 numeric).
- **Skip logic preserved:** a blank in SHED usually means "never asked," not "declined to answer." Blank categorical answers are encoded as their own `NOT_ASKED` category instead of being dropped. Requiring complete rows would leave zero respondents.
- **Numeric features:** median-imputed with missingness indicators, then standardized.
- **Split:** 80/20 train/test (10,347 / 2,587), stratified on the target. The split is saved and reused by every model.

**Key insights and challenges**

- **Weights change the answer.** The unweighted share of households able to cover $400 is 64.93%, while the weighted share is 63.14%. A 1.8-point gap would have broken the replication.
- **Near-target predictors.** `B2` (overall financial well-being) and `EF1` (has a three-month emergency fund) are not the target, but they describe nearly the same condition. We report results with and without them so their influence is visible.
- **Heavy structural missingness.** Many questions are asked of fewer than 1% of respondents (see `outputs/tables/missingness_report.csv`).
- **Self-reported data.** All responses are self-reported and carry measurement error.

Supporting documentation is in `documents/`: a codebook glossary, a variable reference guide, and data-processing notes.

---

## 🧠 **Model Development**

**Models**

- **Baselines:** majority class (always predicts "resilient") and weighted random. Every model must beat both.
- **Logistic regression:** survey-weighted, on one-hot-encoded features.
- **Random forest:** the tree-based model.
- **XGBoost:** the gradient-boosted model, using native categorical handling.
- **K-prototypes:** unsupervised segmentation for mixed numeric and categorical data.

**Features**

All supervised models use the same 12 hand-selected predictors, chosen for interpretability and relevance:

| Variable | Meaning |
|---|---|
| `B2` | Overall financial well-being *(near-target)* |
| `EF1` | Has a three-month emergency fund *(near-target)* |
| `ppinc7` | Household income |
| `FD3` | Food sufficiency |
| `E2B` | Employment-related question from the SHED E module |
| `A6` | Confidence question from the SHED A module |
| `ppeduc5` | Education |
| `GH1` | Housing (own, rent, or neither) |
| `I9` | Month-to-month income volatility |
| `ppemploy` | Employment status |
| `ppage` | Age |
| `pphhsize` | Household size |

**Hyperparameter tuning**

- Tuned with 5-fold, survey-weighted cross-validation on the training set only, ranked by Brier score. The test set was never used to choose settings.
- **XGBoost:** `max_depth=3`, `learning_rate=0.03`, 200 trees, `min_child_weight=5`. Default XGBoost overfit (ROC AUC 0.876).
- **Random forest:** `max_depth=10`, `min_samples_leaf=5`, `max_features="sqrt"`, 300 trees.

**Calibration**

Each model was also wrapped in `CalibratedClassifierCV` (isotonic, 5-fold, survey-weighted). Because scikit-learn's `calibration_curve` does not accept survey weights, we computed weighted calibration curves directly, using 10 equal-width bins.

**Segmentation**

K-prototypes was fit on 15 features that are asked of every respondent. Target, near-target, and demographic variables were left out, so the segments could not simply rediscover fragility and could be audited against demographics afterward. We chose k = 3 using the elbow curve and a 30-sample bootstrap stability check.

---

## 📈 **Results & Key Findings**

**Model performance** (survey-weighted, held-out test set of 2,587 respondents, 0.5 threshold)

| Model | ROC AUC | PR AUC | Brier ↓ | Accuracy | Precision | Recall | F1 |
|---|---|---|---|---|---|---|---|
| Majority-class baseline | 0.500 | 0.370 | 0.370 | 0.630 | 0.000 | 0.000 | 0.000 |
| Weighted-random baseline | 0.498 | 0.370 | 0.469 | 0.531 | 0.368 | 0.372 | 0.370 |
| **Logistic Regression** | **0.899** | **0.836** | **0.120** | **0.839** | **0.802** | 0.752 | 0.776 |
| Random Forest | 0.895 | 0.828 | 0.123 | 0.832 | 0.772 | 0.775 | 0.774 |
| XGBoost (tuned) | **0.900** | 0.834 | **0.120** | **0.839** | 0.788 | 0.772 | **0.780** |
| Logistic Regression (no B2/EF1) | 0.867 | 0.792 | 0.140 | 0.798 | 0.761 | 0.662 | 0.708 |
| XGBoost (tuned, no B2/EF1) | 0.869 | 0.796 | 0.138 | 0.800 | 0.753 | 0.686 | 0.718 |

![ROC and precision-recall curves](outputs/figures/model_comparison_roc_pr.png)

![Calibration curves](outputs/figures/model_comparison_calibration.png)

**Key findings**

- **All three models perform almost the same.** With 12 mostly categorical features there are few nonlinear patterns or interactions left for tree models to exploit. Logistic regression is the recommended primary model because it is just as accurate and easier to explain.
- **The models are already well calibrated.** Isotonic calibration slightly raised each model's Brier score (by about 0.001–0.002), so the uncalibrated models are kept. XGBoost is slightly overconfident in its top bin (predicted 94%, observed 90%).
- **Near-target features matter, but are not essential.** Removing `B2` and `EF1` lowers ROC AUC by about 0.03 for both logistic regression and XGBoost. Both models still far outperform the baselines.
- **Strongest drivers of fragility** (logistic regression coefficients): finding it difficult to get by (`B2`), having no three-month emergency fund (`EF1`), household income below $25,000, sometimes or often not having enough to eat (`FD3`), renting, lower education, and income that varies from month to month. Full coefficients are in `outputs/tables/logistic_coefficients.csv`.
- **Segments are stable and meaningful.** The three K-prototypes segments have a mean bootstrap ARI of 0.966, and every segment keeps an average Jaccard similarity of at least 0.96. A four-segment solution gave a sharper fragility split but did not replicate (mean ARI 0.591). Segment fragility rates differ sharply, even though the target was used only to order the segments after clustering.
- **Segments partly follow demographics.** Age and income have the strongest association with segment membership, education and race/ethnicity are moderate, and gender, region, and metro status are weak. This was an audit of overlap with protected groups, not targeting by group.

---

## 🚀 **Next Steps**

- **Explainability:** produce SHAP global and local explanations, and compare them with the logistic regression coefficients.
- **Subgroup fairness audit:** report recall and calibration per demographic subgroup, not just overall.
- **Full feature set:** train on all 444 preprocessed predictors from `03_preprocessing`, where boosting is more likely to outperform logistic regression.
- **Resilience dashboard:** build a dashboard and evidence-backed conversation prompts for non-technical users.
- **Stretch goals:**
  - Extend to survey years 2019–2025 and test whether a model trained on one year holds up on a later one.
  - Model the secondary `B2` target and report where it disagrees with `pay_casheqv`.
  - Build an interactive "household explorer" that shows how a prediction moves when one input changes.

**Limitations**

- SHED data is self-reported and cross-sectional, so the models describe associations, not causes.
- `B2` and `EF1` overlap heavily with the target, which inflates headline performance.
- The survey is not designed for state-level estimates, so geography is limited to region and division.

---

## 📝 **License**

License to be confirmed with our Challenge Advisor. The SHED data is public-use microdata published by the Federal Reserve Board.

---

## 📄 **References**

- Board of Governors of the Federal Reserve System, *Survey of Household Economics and Decisionmaking* [dataset], https://doi.org/10.17016/datasets.002
- [Report on the Economic Well-Being of U.S. Households in 2025](https://www.federalreserve.gov/publications/2026-economic-well-being-of-us-households-in-2025-savings-investments.htm)
- [SHED 2025 Codebook](https://www.federalreserve.gov/consumerscommunities/files/SHED_2025codebook.pdf)
- [SHED Supplemental Appendix A (questionnaire)](https://www.federalreserve.gov/publications/2026-supplemental-appendixes-report-economic-well-being-us-households-2025-appendix-a.htm) and [Appendix B (response tables)](https://www.federalreserve.gov/publications/2026-supplemental-appendixes-report-economic-well-being-us-households-2025-appendix-b.htm)
- [SHED FAQ](https://www.federalreserve.gov/consumerscommunities/shed-faqs.htm)
- [scikit-learn: Probability calibration](https://scikit-learn.org/stable/modules/calibration.html)
- [kmodes: K-prototypes for mixed data](https://github.com/nicodv/kmodes)
- Hennig, C. (2007). Cluster-wise assessment of cluster stability. *Computational Statistics & Data Analysis*, 52(1), 258–271.

---

## 🙏 **Acknowledgements**

Thank you to our Challenge Advisor, **Nathan Rickert** (Thrivent), and our AI Studio Coach, **Julio Contreras** (Break Through Tech), for their guidance throughout the project, and to the Break Through Tech AI Studio program for making this collaboration possible.
