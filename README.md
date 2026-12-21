# Business Analytics Case Studies — Power BI & SAS JMP

An end-to-end **Descriptive and Predictive Business Analytics** portfolio translating raw transactional and subscription customer data into executive BI dashboards, statistical spend models, and targeted customer-retention strategies.

---

## 1. Overview & Case Study Matrix

| Module | Domain & Business Focus | Core Tools & Methods | Key Verified Outputs |
| --- | --- | --- | --- |
| **[01 — Descriptive Analytics](01-descriptive-power-bi/notes.md)** | Canadian National Retail Sales & Profitability Dashboard | **Power BI**, Power Query ETL, Star Schema (`1 -> *`), Interactive Slicers & Visuals | `$663K` total sales KPI across `500` customers; Star Schema (`Sales` ↔ `Products`, `Customers`, `Regions`); category concentration & provincial distribution analysis |
| **[02 — Predictive Analytics](02-predictive-jmp-sas/notes.md)** | Subscription Wellness Spend Prediction & Customer Segmentation | **SAS JMP**, Imputation & Single-Pass Outlier Exclusion, 60/40 Standard Least Squares Regression, K-Means Clustering (CCC) | **`R² = 0.78`**, **`RMSE = 146.97`** (`p < .0001`) predicting 90-day spend; 3 behavioral clusters (`N = 994`) uncovering a `35.7%` over-discounting gap and a `0.45%` renewal churn cohort |

---

## 2. Case Study 1: Descriptive Analytics — National Retail BI Dashboard (Power BI)

### Business Problem
Retail managers operating across multiple Canadian provinces and product lines need a unified view of revenue drivers, customer-account concentration, provincial reach, and monthly sales volatility without manual spreadsheet consolidation.

### Star Schema Architecture
Built a normalized **Star Schema** in Power BI linking a central **`Sales`** fact table (`SaleID`, `Date`, `Quantity`, `UnitPrice`, `DiscountApplied`, `Total Cost`, `Total Sales`, `Total Profit`) via clean **one-to-many (`1` → `*`)** relationships to three dimension tables: **`Products`**, **`Customers`**, and **`Regions`**.

![Power BI Star Schema Data Model](01-descriptive-power-bi/star-schema-model.png)

### Interactive Executive Dashboard

![Canadian National Retail Sales Dashboard](01-descriptive-power-bi/retail-sales-dashboard.png)

### Verified Insights & Managerial Recommendations
- **Category Concentration Risk:** Out of **`$663K`** in total sales, **Electronics** dominates revenue (over `$0.5M`), followed distantly by **Furniture** (under `$0.1M`), with **Beauty**, **Clothing**, and **Groceries** contributing minimal share.
- **Account & Geographic Footprint:** The top 3 individual customers (`Quinn Hernandez` `$57K`, `Drew Anderson` `$49K`, `Emerson Hernandez` `$35K`) generate **`$141K`** (`21.3%` of total revenue). Across `500` customers, **Ontario** (`116`, `23.2%`) and **Quebec** (`98`, `19.6%`) represent **`42.8%`** of the national customer base, followed by **British Columbia** (`64`, `12.8%`) and **Alberta** (`53`, `10.6%`).
- **Recommendations:**
  1. **Reduce Single-Category Exposure:** Pair high-volume Electronics purchases with Furniture/accessory attach bundles across `Corporate` and `Small Business` segments while monitoring `Total Profit` margin.
  2. **Stabilize Volatility & Retain Key Accounts:** Implement proactive account management for top-revenue buyers and run targeted off-peak promotions in Prairie and Atlantic markets (`Manitoba` `9.8%`, `Saskatchewan` `8.4%`, `Nova Scotia` `5.8%`, `New Brunswick` `4.2%`) to smooth the sharp monthly revenue swings observed across 2023–2025.

Full technical walkthrough: [01-descriptive-power-bi/notes.md](01-descriptive-power-bi/notes.md).

---

## 3. Case Study 2: Predictive Analytics — Customer Spend & Segmentation (SAS JMP)

### Business Problem
A subscription wellness business needs to quantify the true drivers of 90-day customer spend (`Imputed_spend_90d`) and segment its customer base so retention spend targets members who are genuinely at risk—rather than eroding margin by over-discounting loyal subscribers.

### Pipeline: Data Prep → 60/40 Regression → K-Means Segmentation
1. **Data Preparation:** Error recoding, automated imputation (`Imputed_*` fields), and single-pass outlier exclusion resulting in **`N = 994`** active customer records.
2. **Standard Least Squares Regression (60/40 Train/Validation):** Achieved **`R² = 0.78`** and **`RMSE = 146.97`** (`p < .0001`). Weekly engagement (`Imputed_sessions_per_week`, **LogWorth `102.010`**) is by far the #1 driver of 90-day spend, followed by `Imputed_discount_rate` (`67.975`), `Imputed_satisfaction` (`60.063`), `Imputed_plan_tier` (`60.046`), `Imputed_tenure_months` (`23.880`), and `Imputed_age` (`14.733`)—all significant at `p < 0.00001`.

![Effect Summary Ranking Spend Predictors](02-predictive-jmp-sas/effect-summary.png)

![Actual by Predicted Plot for 90-Day Spend](02-predictive-jmp-sas/actual-by-predicted.png)

3. **K-Means Segmentation (`Columns Scaled Individually`):** Evaluated `K = 3..6` via Cubic Clustering Criterion (`CCC`: `K=3` `-0.2803`, `K=4` `-0.1992` optimal CCC, `K=5` `-6.1025`, `K=6` `-4.3264`) and selected **`K = 3`** (converged at `Step 12`, `Criterion = 0`) for clean, actionable commercial personas.

![K-Means Cluster Comparison via CCC](02-predictive-jmp-sas/cluster-comparison.png)

![K-Means Cluster Summary and Means](02-predictive-jmp-sas/cluster-summary-means.png)

### Verified Customer Segments & Marketing Strategy

| Segment | Size (`%`) | Sessions/Wk | Satisfaction | Avg Discount | 90d Renewal | Avg 90d Spend | Strategic Action |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| **Cluster 1: Discount-Sensitive Loyalists** | `390` (`39.2%`) | `4.51` | `3.15` | **`35.7%`** | **`100.0%`** | `$1,280.28` | **Recover margin:** Taper blanket ~36% discounts toward value-added loyalty perks while monitoring weekly sessions. |
| **Cluster 2: High-Value Core Champions** | `384` (`38.6%`) | **`5.22`** | **`3.41`** | **`12.8%`** | **`99.2%`** | **`$1,636.09`** | **Protect & expand:** Avoid unnecessary discounting; deploy VIP perks, referrals, and premium tier upsells. |
| **Cluster 3: Disengaged Churn-Risk Members** | `220` (`22.1%`) | **`2.76`** | **`1.88`** | `26.1%` | **`0.45%`** | `$1,161.73` | **Fix engagement, not price:** Discounts failed to prevent churn; launch guided habit-rebuilding & service recovery when usage falls below 3.5 sessions/wk. |

Full statistical notes: [02-predictive-jmp-sas/notes.md](02-predictive-jmp-sas/notes.md).

---

## 4. Methodology & Next Module
All visuals are exported directly from Power BI and SAS JMP without raw proprietary datasets (`.xlsx`, `.pbix`, `.jmp`) committed to version control, and all metrics trace strictly to the verified model outputs above. Module 03 — Prescriptive Analytics (Linear Programming & Optimization in RStudio) is being packaged next.
