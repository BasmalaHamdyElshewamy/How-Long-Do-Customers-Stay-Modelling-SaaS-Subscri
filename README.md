# How Long Do Customers Stay? Modelling SaaS Subscription Lifetimes

Survival analysis of a SaaS company's subscription history to answer one practical question:

> **How long do customers stay, and how likely is a new customer to cancel within their first year?**

## Why this project

Subscription businesses need to know not only *how many* customers cancel, but *when*. Most subscriptions in this data are still active, so their final length is unknown (censored). Dropping them or treating them as "never cancelled" would give misleading results. Survival analysis uses the partial information from active subscriptions instead of discarding it.

## Dataset

- **Source:** [SaaS Subscription and Churn Analytics Dataset (Kaggle)](https://www.kaggle.com/datasets/rivalytics/saas-subscription-and-churn-analytics-dataset)
- **Files used:** `ravenstack_subscriptions.csv` (main table) and `ravenstack_accounts.csv` (industry, country, referral source)
- **Observation window:** about two years
- **Active (censored) subscriptions:** 4,514 at the end of the window

> The data is not included in this repo. Download it from the Kaggle link above.

## Objectives

1. **Describe** actual subscription lifetimes with a Kaplan-Meier curve (no assumptions).
2. **Model** lifetimes with a parametric distribution, chosen by comparing 7 candidates using AIC and BIC.
3. **Measure how risk changes with age** by estimating the hazard rate.
4. **Forecast churn** among current active customers over 1, 3, 6 and 12 months, with confidence intervals.
5. **Predict an individual's risk** with an interactive sign-up form that returns the probability of cancelling within 12 months.

## Methods

| Step | What it does | Why |
|---|---|---|
| Kaplan-Meier | Estimates survival directly from the data | Shows what actually happened |
| Parametric models | Fits Weibull, Exponential, Log-Logistic, Log-Normal, Gamma, Generalized Gamma, Gompertz | Smooth estimates and forecasts |
| AIC / BIC | Compares models and penalises complexity | Avoids choosing a model just because it is flexible |
| Cluster bootstrap | Resamples whole accounts | Honest uncertainty, since subscriptions of one account are correlated |
| Log-Normal AFT | Lets sign-up details shift each customer's survival curve | Individual prediction |

## Key findings

- **Early survival is high.** The Kaplan-Meier estimate shows about **92%** of new subscriptions still active at 90 days.
- **Best-fitting model:** Log-Normal, selected by AIC and BIC (Generalized Gamma was a plausible alternative under AIC). Its curve closely tracks the Kaplan-Meier curve across the whole observation window.
- **Risk falls sharply with age.** Daily cancellation risk per 1,000 active customers:

| Subscription age | Cancellations per 1,000 active customers per day |
|---|---|
| 30 days | ~0.90 |
| 90 days | ~0.51 |
| 365 days | ~0.23 |
| 720 days | ~0.15 |

- **Business takeaway:** onboarding and retention effort should be concentrated in the **first 90 days**. Customers who get past their first quarter are much more likely to become stable long-term subscribers.
- **Churn forecast for the current active customers:** about **67** expected cancellations within 30 days and about **434** within 365 days, which corresponds to a churn rate from roughly 1.5% to 9.6% depending on the horizon.

![Failure rate over subscription age](failure_rate.png)

## Interactive churn predictor

The last section of the notebook is a sign-up style form (built with `ipywidgets`). Given a new customer's plan, seats, billing frequency, trial status, auto-renew, industry, country and referral source, it returns:

`P(cancel within 12 months) = 1 - S(365 | customer details)`

and compares it with the average customer. The widget only works when the notebook is run (on Kaggle or locally), not in GitHub's static preview.

## Limitations

- Estimates assume future customers behave like past ones.
- The individual prediction uses only information known at sign-up, so it cannot react to later behaviour.
- Forecasts beyond the observed period (about two years) are extrapolations and should be read with caution.

## Tools

Python, pandas, NumPy, SciPy, lifelines, Matplotlib, ipywidgets

## Files

- `how-long-do-customers-stay-modelling-saas-subscri.ipynb`: the full analysis
- `failure_rate.png`: hazard-rate plot used above

## Run it yourself

```bash
pip install lifelines pandas numpy scipy matplotlib ipywidgets
```

Then download the dataset from Kaggle, update the `path` variable in the notebook to point to your copy, and run all cells.

## Links

- [Notebook on Kaggle](https://www.kaggle.com/code/basmalaelshewamy/how-long-do-customers-stay-modelling-saas-subscri)le.com/code/basmalaelshewamy/how-long-do-customers-stay-modelling-saas-subscri))
