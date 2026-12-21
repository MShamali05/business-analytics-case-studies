# Case Study 2 — Predictive Analytics: Subscription Wellness Spend Prediction & Customer Segmentation (SAS JMP)

## 1. Business Context & Analytical Objective
Subscription wellness businesses face a dual revenue-management challenge: understanding which behavioral and pricing variables actually drive 90-day customer spend, and identifying which customer cohorts are silently heading toward churn versus being over-discounted unnecessarily. This case study builds an end-to-end **SAS JMP** workflow combining **data preparation**, a **60/40 Train/Validation Standard Least Squares regression model** predicting 90-day spend (`Imputed_spend_90d`), and **K-Means customer segmentation** across `N = 994` active customer records.

---

## 2. Data Preparation Pipeline
Before modeling, raw customer records underwent a structured cleaning pipeline in SAS JMP:
1. **Error Recoding:** Invalid or out-of-domain data-entry artifacts were recoded to missing so corrupt values could not distort regression slopes or cluster centroids.
2. **Automated Imputation:** Missing values across numeric and categorical predictors (`Imputed_sessions_per_week`, `Imputed_discount_rate`, `Imputed_satisfaction`, `Imputed_plan_tier`, `Imputed_tenure_months`, `Imputed_age`) and targets (`Imputed_spend_90d`, `Imputed_renew_90d`) were imputed systematically to retain full sample power without listwise deletion bias.
3. **Single-Pass Outlier Exclusion:** Extreme anomalous observations were excluded in a single disciplined pass (avoiding iterative p-hacking), leaving a clean analytical sample of **`N = 994`** customers (`390 + 384 + 220`).

---

## 3. Supervised Modeling: 90-Day Spend Regression (60/40 Train/Validation)

### Model Fit (`Actual by Predicted Plot`)

![Actual by Predicted Plot for Imputed 90-Day Spend](actual-by-predicted.png)

- **Model Type:** Standard Least Squares Linear Regression (60% Training / 40% Validation split).
- **Coefficient of Determination (`R²` / `RSq`):** **`0.78`** — the six predictors explain **78%** of the variance in 90-day customer spend across the ~$600–$2,200 range.
- **Root Mean Squared Error (`RMSE`):** **`146.97`** (`PValue < .0001`), confirming strong linear alignment between predicted and actual spend across both training and validation observations.

### Predictor Ranking (`Effect Summary`)

![Effect Summary Ranking Top Spend Predictors](effect-summary.png)

| Rank | Predictor (`Source`) | LogWorth | P-Value | Operational Interpretation |
| --- | --- | ---: | ---: | --- |
| **1** | `Imputed_sessions_per_week` | **102.010** | `0.00000` | Dominant spend driver—weekly product engagement outweighs every pricing and demographic variable. |
| **2** | `Imputed_discount_rate` | **67.975** | `0.00000` | Second-largest driver—discounting materially alters net realized 90-day spend. |
| **3** | `Imputed_satisfaction` | **60.063** | `0.00000` | Strong behavioral driver tied directly to recurring spend and renewal likelihood. |
| **4** | `Imputed_plan_tier` | **60.046** | `0.00000` | Plan structure carries virtually equal explanatory weight to satisfaction. |
| **5** | `Imputed_tenure_months` | **23.880** | `0.00000` | Longer customer tenure adds measurable spend stability. |
| **6** | `Imputed_age` | **14.733** | `0.00000` | Statistically significant but substantially weaker than behavioral engagement metrics. |

---

## 4. Unsupervised Modeling: K-Means Customer Segmentation

### Cluster Count Selection (`Cluster Comparison`)

![K-Means Cluster Comparison via CCC](cluster-comparison.png)

Evaluated `K = 3, 4, 5, 6` with **Columns Scaled Individually** using the Cubic Clustering Criterion (`CCC`):
- `K = 3`: `CCC = -0.2803`
- `K = 4`: `CCC = -0.1992` (`Optimal CCC`)
- `K = 5`: `CCC = -6.1025`
- `K = 6`: `CCC = -4.3264`

**Selection Rationale:** While `K = 4` achieved a marginally higher CCC (`-0.1992` vs. `-0.2803`), **`K = 3`** was selected for campaign operability and clean persona separation—converging cleanly at `Step 12` (`Criterion = 0`) into three sharply distinct behavioral cohorts.

### Segment Profiles (`Cluster Summary & Means`, `K = 3`, `N = 994`)

![K-Means Cluster Summary and Means for 3 Segments](cluster-summary-means.png)

| Cluster | Segment Label | Count (`%`) | Avg Age | Avg Tenure (Mos) | Sessions / Week | Avg Satisfaction | Avg Discount Rate | 90-Day Renewal Rate | Avg 90-Day Spend |
| :---: | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **1** | **Discount-Sensitive Loyalists** | `390` (`39.2%`) | `44.74` | `30.08` | `4.51` | `3.15` | **`35.7%`** | **`100.0%`** | **`$1,280.28`** |
| **2** | **High-Value Core Champions** | `384` (`38.6%`) | `44.82` | **`33.19`** | **`5.22`** | **`3.41`** | **`12.8%`** | **`99.2%`** | **`$1,636.09`** |
| **3** | **Disengaged Churn-Risk Members** | `220` (`22.1%`) | `40.35` | `22.01` | **`2.76`** | **`1.88`** | `26.1%` | **`0.45%`** | **`$1,161.73`** |

---

## 5. Key Diagnostic Insights & Targeted Retention Strategy

1. **Cluster 1 — Discount-Sensitive Loyalists (`n = 390`, `39.2%`) → Stop Margin Leakage:**
   - **Finding:** Renews at **`100.0%`** with strong habit formation (`4.51` sessions/week, `3.15` satisfaction), yet receives the **highest average discount (`35.7%`)**—yielding **`$355.81` less** 90-day spend per member than Cluster 2 (`$1,280.28` vs. `$1,636.09`).
   - **Action:** Gradually step down blanket promotional discounts (e.g., migrate toward `15%–20%` loyalty perks or tier-upgrade bundles rather than flat `~36%` markdowns) while monitoring weekly session frequency (`Imputed_sessions_per_week`) as an early warning guardrail.
2. **Cluster 2 — High-Value Core Champions (`n = 384`, `38.6%`) → Protect & Expand LTV:**
   - **Finding:** Highest engagement (`5.22` sessions/week), highest satisfaction (`3.41`), longest tenure (`33.19` months), lowest discount reliance (`12.8%`), near-perfect retention (`99.2%`), and top 90-day spend (`$1,636.09`).
   - **Action:** Avoid unnecessary price discounting; reinforce retention with VIP recognition, referral incentives, and premium add-on tiers that reward high weekly usage.
3. **Cluster 3 — Disengaged Churn-Risk Members (`n = 220`, `22.1%`) → Fix Engagement, Not Coupons:**
   - **Finding:** Renewal collapses to **`0.45%`** (`0.0045`) even though these members already receive **`26.1%` average discounts**. Their defining weakness is critically low engagement (`2.76` sessions/week) and satisfaction (`1.88`).
   - **Action:** Because the regression confirms `Imputed_sessions_per_week` (`LogWorth = 102.010`) and `Imputed_satisfaction` (`LogWorth = 60.063`) are the primary levers—not deeper discounting—deploy proactive habit-rebuilding onboarding, guided weekly session goals, and targeted customer-success outreach triggered whenever usage drops below `3.5` sessions/week.
