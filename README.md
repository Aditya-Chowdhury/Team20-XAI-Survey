# Explainable AI survey and reproduction studies

**Team 20** at Shahjalal University of Science and Technology

| Member | Registration | Proposed review focus | Speaking slot |
|---|---|---|---|
| Aditya Chowdhury | 2022831014 | P01 diabetes, taxonomy and comparison | Slides 1–4, 0:00–2:20 |
| Shagnik Paul | 2022831004 | P02 kidney disease, SHAP and LIME | Slides 5–7, 2:20–4:40 |
| Promit Pallab Sarkar | 2022831011 | P06 breast cancer classification, gaps and conclusions | Slides 8–10, 4:40–7:00 |

[Presentation](presentation/Team20_XAI_Three_Speakers.pptx) · [Script PDF](presentation/Team20_Three_Speaker_Script.pdf) · [Editable script](presentation/Team20_Three_Speaker_Script.docx) · [Reading assignments](survey/Reading_Plan.md)

Each speaker has 2 minutes 20 seconds. Slides 11–15 provide references for the three-minute Q&A. Everyone should prepare for questions on all three notebooks. The reading plan applies the original three-PDF rule to each of the three students. Confirm the revised individual marking arrangement with the instructor.

How well do explanations agree across repeated experiments? This survey covers 30 publications from 2024–2026. Three studies cover prediction and explanation quality. All three implementations examine global SHAP rankings and local LIME explanations for binary classifiers on public tabular datasets. The saved runs are coursework experiments, unsuitable for clinical decisions.

[Annotated spreadsheet](survey/Team20_XAI_Survey.xlsx) · [Diabetes notebook](notebooks/Team20_P01_Diabetes.ipynb) · [Kidney notebook](notebooks/Team20_P02_Kidney.ipynb)

The spreadsheet's **Papers** sheet contains bibliographic records, DOI and PDF links, proposed reading assignments and a reading tracker. **Evidence** compares methods, datasets and findings and separates discussion questions from published claims. **Colab** outlines the original experiment plan. The executed notebooks and run files document what was actually tested.

## P06 breast cancer classification

[Promit’s notebook](notebooks/Team20_P06_Breast_Cancer.ipynb) · [Open in Colab](https://colab.research.google.com/github/Aditya-Chowdhury/Team20-XAI-Survey/blob/main/notebooks/Team20_P06_Breast_Cancer.ipynb) · [Arravalli et al., Scientific Reports (2025)](https://doi.org/10.1038/s41598-025-12644-w) · [UCTH v2](https://doi.org/10.17632/63fpbc9cm4.2)

The local CPU run targets Table 7 and Figures 10–11. It uses eight base classifiers, their class probabilities and a logistic meta-model. The experiment classifies existing tumors. It does not predict future disease risk.

| Table 7 metric | Published | Seed 42 | Difference |
|---|---:|---:|---:|
| Forest accuracy | 89% | 88.71% | −0.29 pp |
| Forest F1 | 84% | 86.27% | +2.27 pp |
| Stack accuracy | 84% | 80.65% | −3.35 pp |
| Stack F1 | 83% | 75.00% | −8.00 pp |
| Stack recall | 86% | 66.67% | −19.33 pp |
| Stack ROC-AUC | 0.9300 | 0.9090 | −0.0210 |

The CSV mirror matches the Mendeley checksum. Of 213 records, eight have incomplete predictors (14 missing markers versus 13 reported). The 205 complete records yielded 143 training and 62 test cases. Only training data entered MaxAbs scaling and Borderline-SMOTE fitting. The stack missed nine of 27 malignant cases. Accuracy ranged from 80.65% to 88.71% across seeds 42–46.

We reused Table 8 hyperparameters. The original grid search, three additional explanation methods and the statistical analyses are outside this rerun. The exact split is unknown. Training the stack on in-sample probabilities can overfit. The notebook explains how we resolved conflicting LightGBM aliases and compares malignant-class metrics with the published numbers.

SHAP ranked involved nodes, tumor size, breast quadrant and age highest. Three overlap with the paper’s four leading features. For the first predicted malignant test case, LIME emphasized involved nodes and metastasis. A point estimate of 98.61% came close to the stack’s 99.11%, with local R² of 0.478. The source paper does not identify its exact example rows.

[Log](runs/P06/training.log) · [CatBoost loss](runs/P06/catboost_loss.csv) · [Comparison](runs/P06/comparison.csv) · [Sensitivity](runs/P06/sensitivity.csv) · [Predictions](runs/P06/held_out.csv) · [ROC and confusion matrix](runs/P06/classification.png) · [SHAP overview](runs/P06/shap_global.png) · [SHAP waterfall](runs/P06/shap_local.png) · [LIME](runs/P06/lime.png)

For P06 locally use a fresh Python 3.12 environment and run `python -m pip install -r runs/P06/requirements.txt jupyterlab`. Launch `jupyter lab` and run the notebook from top to bottom.

## P01 and P02 measured results

These values come from local CPU runs on 29 December 2026. P01 also completed in Google Colab with the same primary accuracy. P02 was executed locally. Each comparison CSV reports measured minus published in fractional units. The table below expresses accuracy and F1 differences in percentage points (pp).

| Experiment | Metric | Published | Measured | Difference |
|---|---|---:|---:|---:|
| P01 random forest, Table 7 | Accuracy | 78.00% | 79.22% | +1.22 pp |
| P01 stack, Table 5 | Accuracy | 86.00% | 83.12% | −2.88 pp |
| P01 stack, Table 5 | F1 | 88.00% | 75.47% | −12.53 pp |
| P01 five splits, Table 6 | Mean accuracy | 79.48% | 77.66% | −1.82 pp |
| P02 XGBoost without SMOTE, Table 5 | Mean accuracy | 94.30% | 97.25% | +2.95 pp |
| P02 XGBoost with SMOTE, Table 6 | Mean accuracy | 94.60% | 94.75% | +0.15 pp |
| P02 XGBoost with SMOTE, Table 6 | Mean ROC-AUC | 0.9480 | 0.9948 | +0.0468 |

[All P01 comparisons](runs/P01/comparison.csv) · [All P02 comparisons](runs/P02/comparison.csv)

**Main findings.** The P01 stack classified 64 of 77 test cases correctly, but its F1 was substantially lower than reported. On P02, SMOTE reduced mean accuracy by 2.5 pp on the same outer folds. The raw AUC comparison cannot establish superiority because the paper describes adjustments to performance estimates.

## Reproduce in Google Colab

1. Download any notebook from the links above using GitHub's **Download raw file** button.
2. Go to [Google Colab](https://colab.research.google.com/), choose **File → Upload notebook** and select the downloaded file.
3. Start a fresh Python CPU runtime. Use **Runtime → Run all**. The setup cell installs missing model and explanation packages. If a restart is requested, restart and run all cells again.
4. All three notebooks fetch public CSVs and check their SHA-256 digests before training. Internet access is required. If a digest fails, compare the source version, row order and formatting with the cited data before changing the expected digest.
5. Confirm the final log reports 77 evaluated predictions for P01 or 400 for P02. P06 evaluates 62 test records and produces Team20_P06_Breast_Cancer.zip. Download the resulting ZIP from the Files pane before disconnecting. Save the executed notebook as well. Run one experiment at a time if session capacity is limited.

## Reproduce locally

Use Python 3.12 with a separate virtual environment. From the repository root, run the following commands in Windows Command Prompt.

~~~bat
py -3.12 -m venv .venv
.venv\Scripts\activate
python -m pip install -r runs/P01/requirements.txt -r runs/P02/requirements.txt jupyterlab
python -m jupyterlab
~~~

On Linux or macOS use python3.12 -m venv .venv and source .venv/bin/activate instead of the first two commands. Open a file under **notebooks**, select the environment's Python kernel and run all cells in order. The recorded versions cover the main dependencies. Hardware, package versions and randomization can affect exact scores.

## P01 — Diabetes prediction

[Awan et al. (2026), Explainable diabetes prediction using a stacked ensemble framework](https://doi.org/10.1371/journal.pone.0352313) · [Kaggle dataset](https://www.kaggle.com/datasets/uciml/pima-indians-diabetes-database) · [CSV mirror used](https://raw.githubusercontent.com/jbrownlee/Datasets/master/pima-indians-diabetes.data.csv)

- Use all 768 rows and stratified 90/10 splits with seeds 42–46. Seed 42 is the prespecified primary run. Positive class means diabetes.
- Treat zero values in five physiological measurements as missing. Preserve zero pregnancies. Fit median imputation, standardization and ANOVA top-four selection on training rows. Balance with SMOTE.
- Train a random forest, gradient boosting classifier and probabilistic SVC. Pass in-sample positive probabilities to CatBoost as an interpretation of the paper's stacking protocol. This can overfit. The split and meta-feature encoding may differ from the authors' implementation.
- Explain the full stack using exact SHAP over four features and a 64-row training background. Glucose and BMI ranked highest. Training-only selection included insulin in place of pregnancies. LIME on true-positive row 484 had local R² of 0.36.

[Training log](runs/P01/training.log) · [Five splits](runs/P01/split_metrics.csv) · [Held-out predictions](runs/P01/held_out.csv) · [CatBoost iteration losses](runs/P01/catboost_42.csv)

## P02 — Chronic kidney disease prediction

[Chouit et al. (2026), Interpretable machine learning for chronic kidney disease prediction](https://doi.org/10.1371/journal.pone.0343205) · [UCI dataset](https://archive.ics.uci.edu/dataset/336/chronic+kidney+disease) · [CSV used](https://archive.ics.uci.edu/static/public/336/data.csv)

- Reproduce the public UCI XGBoost experiment only, covering 400 rows and 24 predictors. The hospital cohort and other classifiers are outside scope. Positive class means CKD.
- Use seed 42, ten stratified outer folds and five inner folds. Compare both SMOTE conditions on identical splits. Optimize mean inner ROC-AUC over nine depth and tree-count combinations. This reduces the paper's search space.
- Fit chained numeric imputation and mode imputation with binary category encoding inside each split. At least one imputation reached its iteration limit. See [runtime warnings](runs/P02/kidney_warnings.txt). SMOTE only touches training rows and may generate fractional indicators.
- Section 4.2.1 of the paper describes performance caps and added noise under certain conditions. We preserve raw scores. The exact effects of the authors' adjustments are unknown.
- Pool TreeSHAP values from held-out folds using each model's training background. Packed cell volume ranked first, followed by specific gravity, hemoglobin and creatinine. Row 50 may differ from the paper's sample numbering. Its LIME R² was 0.32.

[Training log](runs/P02/training.log) · [900 tuning scores](runs/P02/inner_search.csv) · [20 outer evaluations](runs/P02/outer_metrics.csv) · [Predictions](runs/P02/predictions.csv) · [Training losses](runs/P02/training_loss.csv)

## P01 and P02 visual evidence

| Plot | P01 | P02 |
|---|---|---|
| Mean impact and direction | [SHAP summary](runs/P01/shap_global.png) | [SHAP summary](runs/P02/shap_global.png) |
| Individual contribution | [SHAP waterfall](runs/P01/shap_local.png) | [SHAP waterfall](runs/P02/shap_local.png) |
| Local surrogate | [LIME](runs/P01/lime.png) | [LIME](runs/P02/lime.png) |
| Predictive performance | [Confusion matrix and ROC](runs/P01/classification.png) | [Confusion matrix and ROC](runs/P02/classification.png) |

SHAP values explain changes in positive probability relative to a background. LIME estimates a local linear approximation. Both local fits were weak, so interpret the weights cautiously. Neither method establishes causation. The P02 ROC plot pools predictions and can differ from the average fold AUC.

## Record future runs

Retain the original run folders. Store new outputs under a dated subfolder, record seed and environment changes, and compare the new predictions with the existing CSVs. Commit substantive changes as they happen. This repository imports completed experiments. Its commit dates reflect the upload sequence. Each student should read and annotate their own three papers separately.
