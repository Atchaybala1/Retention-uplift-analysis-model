# Retention Uplift Model

Which customers does an offer actually change? Churn models predict who may leave. Uplift models estimate whose behaviour an offer will change.

## Data
Hillstrom email marketing experiment, women's email vs. no email. The outcome is a website visit, used here as a **proxy** for retention. The email stands in for a discount.

## Method
1. EDA and balance check (standardised mean difference)
2. T-learner and S-learner with random forests
3. Evaluation on a 30% hold-out: uplift@20% and Qini curve
4. Budget recommendation

## Results
Fill in after running.

| Model | uplift@20% |
|---|---|
| Random targeting | _ |
| T-learner | _ |
| S-learner | _ |

**Recommendation:** _

## Assumptions and limits
- 100,000 customers, Rs 1,500 value per extra customer, Rs 200 per offer used (all invented).
- The data is from an email test, not a discount or churn study.
- The better model is chosen on the same hold-out that reports its score, so that score is somewhat optimistic.

## Run it
    pip install -r requirements.txt
    cd notebooks
    jupyter notebook

Run `00_full_pipeline.ipynb` alone, or `01` to `04` in order.

## Structure
    retention-uplift-model/
    ├── README.md
    ├── requirements.txt
    ├── .gitignore
    ├── notebooks/
    │   ├── 00_full_pipeline.ipynb
    │   ├── 01_eda.ipynb
    │   ├── 02_t_learner.ipynb
    │   ├── 03_s_learner.ipynb
    │   └── 04_evaluation_and_budget.ipynb
    └── results/
