# Heart Disease Risk Triage: Staged, Honest, Reproducible ML

> Estimate who needs a cardiac work-up first, using only the information available at each step of the care pathway, with uncertainty reported instead of hidden.

![Python](https://img.shields.io/badge/python-3.10%2B-blue) ![scikit-learn](https://img.shields.io/badge/scikit--learn-pipelines-orange) ![Validation](https://img.shields.io/badge/validation-nested%20CV%20%2B%20hold--out-success) ![Status](https://img.shields.io/badge/status-research%20prototype-lightgrey)

## Why this project is different

Most heart-disease notebooks train one model on all 13 features and report one accuracy. This one asks the question a hospital would ask:

**"How can a model decide who gets the expensive tests if it needs the results of those tests?"**

| Decision point | Model | Features available | CV ROC-AUC |
|---|---|---|---|
| 1. Initial screening | Stage A | history, vitals, resting tests | **0.802** |
| 2. After exercise test | Stage B | A + exercise results | **0.828** |
| 3. After imaging | Stage C | all 13 features | **0.862** |

The 13-feature model is never used for screening. Each stage has its own work-up threshold, and one rule ties it together: **flag = intermediate or high risk**.

## Headline results (180 patients, stage C)

| Metric | Result |
|---|---|
| Nested-CV ROC-AUC | **0.848** (95% CI 0.729 to 0.967) |
| Nested-CV accuracy / sensitivity / specificity (threshold 0.5) | 0.803 / 0.775 / 0.825 |
| Log-loss vs prior-only baseline | 0.494 vs 0.687 |
| Calibration slope | 0.81 |
| Repeated-CV AUC, all 180 patients | 0.879 (CI 0.818 to 0.940) |
| Hold-out AUC (36 patients, used once) | 0.959, a small sample, so cross-validation is the main estimate |
| Work-up threshold 0.12 (assumed 5:1 cost ratio) | sensitivity 0.92, specificity 0.41 when the threshold is chosen *inside* CV |
| Observed disease rate, low / high tier | 7% (n=45) / 87% (n=69) |

Success criteria were fixed before modelling: **4 of 5 met**. The log-loss criterion was not met (p = 0.093, only 15 nested folds, low power) and is reported as a miss, not redefined.

## Visual tour

| | |
|---|---|
| ![target](images/01_target_distribution.png) | ![numeric](images/02_numeric_features.png) |
| ![categorical](images/03_categorical_disease_rates.png) | ![corr](images/04_correlation_heatmap.png) |

**Model screening: 16 families, repeated 5-fold CV, with corrected confidence intervals**
![screening](images/05_model_screening.png)

**Cost-sensitive threshold: a missed disease costs more than a false alarm**
![threshold](images/06_threshold_tradeoff.png)

**ROC, precision-recall, calibration and decision-curve analysis**
![curves](images/07_roc_pr_calibration_dca.png)

**What drives the risk: top features are vessels, thallium result and chest pain type**
![importance](images/08_permutation_importance.png)
![odds](images/09_odds_ratios.png)

**Error analysis: at 0.5 and at the operating threshold**
![confusion](images/10_confusion_matrices.png)

**Would more patients help?**
![learning](images/11_learning_curve.png)

## Method in one minute

- **Leak-free pipelines:** imputation, scaling and encoding fitted inside each training fold.
- **Validation:** stratified 20% hold-out used once; repeated 5-fold CV over 16 model families; nested CV for 6 tuned models; Nadeau-Bengio corrected t-tests and intervals.
- **Pre-set selection rule:** lowest log-loss, then the simplest model within one corrected standard error. This picked an L2 logistic regression, which is interpretable.
- **Beyond accuracy:** calibration, decision curves, threshold-selection optimism, subgroup AUC by sex and age, error analysis, learning curve.
- **Honest baselines:** a five-flag checklist chosen on development data only is compared on the hold-out. No difference can be claimed.
- **Report consistency:** the narrative is generated from executed variables; an audit cell checks saved files against the results.

## Risk tiers and actions (proposed pilot, needs clinical validation)

| Tier | Meaning | Action |
|---|---|---|
| Low | below the stage threshold | routine follow-up, re-score if symptoms change |
| Intermediate | threshold to 0.60 | next test or clinician review |
| High | 0.60 or more | fast-track cardiology review |

## Limitations (read these)

- 180 patients, one source, 69% male: intervals are wide and nothing is externally validated.
- The 5:1 false-negative to false-positive cost ratio and the tier cut-offs are **assumptions**, not clinical estimates.
- Differences between stages and between the top models are not statistically clear.
- This is a research prototype, **not a medical device**.

## Quick start

```bash
git clone https://github.com/kakashsunny/heart-disease-risk-triage.git
cd heart-disease-risk-triage
pip install -r requirements.txt
jupyter notebook notebooks/heart_disease_risk_triage.ipynb
```

Put the `Data` folder (`values.csv`, `labels.csv`) next to the notebook, inside `notebooks/`. A full run takes about 10 minutes; set `FAST_RUN = True` in the setup cell for a 2-minute dry run.

## Repository contents

```
heart-disease-risk-triage/
├── README.md
├── requirements.txt              pinned versions of the reference run
├── notebooks/
│   └── heart_disease_risk_triage.ipynb   full analysis with outputs
├── results/
│   ├── results.json              every headline number, written by the notebook
│   ├── model_comparison_results.csv      screening and nested-CV comparison
│   └── patient_risk_predictions.csv      out-of-sample risk and tier per patient, all three stages
├── models/
│   ├── heart_disease_model.joblib        stage C model
│   └── heart_disease_stage_models.joblib stage A, B and C models
└── images/                       figures used above
```

## Data

The dataset is the DataMites capstone data (PRCP-1016): 180 patients, 13 clinical features.

**[Download the data (zip)](https://d3ilbtxij3aepc.cloudfront.net/projects/CDS-Capstone-Projects/PRCP-1016-HeartDieseasePred.zip)**, unzip it, and place `values.csv` and `labels.csv` in a folder named `Data` next to the notebook (`notebooks/Data/`).

## Author

Built by [@kakashsunny](https://github.com/kakashsunny) as a capstone project. Feedback and ideas are welcome.

If this project was useful or taught you something, a star ⭐ helps others find it.
