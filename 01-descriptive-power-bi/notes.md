# Case Study 1 — Descriptive Analytics: Canadian National Retail BI Dashboard (Power BI)

## 1. Business Context & Analytical Objective
National multi-category retailers frequently track sales in disconnected spreadsheets, making it difficult for commercial leadership to pinpoint category concentration risk, key-account dependency, regional customer reach, and monthly revenue volatility. This case study builds an interactive **Power BI** reporting layer backed by a normalized **Star Schema** data model to evaluate retail performance across Canadian provinces, customer segments, and product categories.

---

## 2. Power Query ETL & Star Schema Data Model

![Power BI Star Schema Data Model](star-schema-model.png)

### Data Preparation (Power Query)
- Standardized column data types across transactional sales, product catalog, customer directory, and provincial geography tables (dates, numeric currency/quantity fields, and integer surrogate keys).
- Verified key uniqueness on all dimension tables (`ProductID`, `CustomerID`, `RegionID`) before establishing relationships to prevent many-to-many ambiguity.
- Validated computed transactional fields (`Total Sales`, `Total Cost`, `Total Profit`) and ensured consistent naming across categories (`Beauty`, `Clothing`, `Electronics`, `Furniture`, `Groceries`) and segments (`Consumer`, `Corporate`, `Small Business`).

### Relational Star Schema Architecture
The model centers on one fact table linked via clean **one-to-many (`1` → `*`)** single-direction relationships to three dimension tables:

| Table | Role | Key Columns |
| --- | --- | --- |
| **`Sales`** | Fact Table | `SaleID`, `Date`, `CustomerID`, `ProductID`, `RegionID`, `Quantity`, `UnitPrice`, `DiscountApplied`, `PaymentMethod`, `Total Cost`, `Total Sales`, `Total Profit` |
| **`Products`** | Dimension (`1 -> *`) | `ProductID`, `ProductName`, `ProductCategory`, `LaunchDate`, `UnitPrice`, `Total Cost` |
| **`Customers`** | Dimension (`1 -> *`) | `CustomerID`, `CustomerName`, `CustomerSegment`, `Age`, `Email` |
| **`Regions`** | Dimension (`1 -> *`) | `RegionID`, `Province`, `Capital`, `Latitude`, `Longitude` |

Using a Star Schema instead of a flat single-table import enables fast cross-filtering from `Product Category` and `Customer Segment` slicers across every visual while keeping DAX aggregations unambiguous.

---

## 3. Executive Dashboard & Verified Findings

![Canadian National Retail Sales Dashboard](retail-sales-dashboard.png)

### Verified Metrics From the Dashboard
- **Total Revenue KPI (`Sum of Total Sales`):** **`$663K`** across the full national portfolio (`500` active customer records across Canadian provinces).
- **Extreme Product Category Concentration:**
  - **Electronics** dominates revenue (over `$0.5M` out of `$663K`), generating the vast majority of sales.
  - **Furniture** is a distant second (under `$0.1M`), while **Beauty**, **Clothing**, and **Groceries** contribute a very small combined fraction of revenue.
- **High-Value Account Concentration (Customer Treemap):**
  - The top 3 individual accounts—`Quinn Hernandez` (`$57K`), `Drew Anderson` (`$49K`), and `Emerson Hernandez` (`$35K`)—generate **`$141K`** combined (~21.3% of total `$663K` revenue), followed closely by `Jordan Young` (`$33K`), `Avery Anderson` (`$32K`), and `Reese Kumar` (`$31K`).
- **Regional Customer Footprint (`Count of CustomerID` by Province):**
  - **Ontario** (`116` customers, `23.2%`) and **Quebec** (`98` customers, `19.6%`) together account for **`42.8%`** of the national customer base.
  - **British Columbia** (`64`, `12.8%`) and **Alberta** (`53`, `10.6%`) form the secondary Western tier (top 4 provinces = `331` customers, `66.2%`).
  - **Manitoba** (`49`, `9.8%`), **Saskatchewan** (`42`, `8.4%`), **Nova Scotia** (`29`, `5.8%`), and **New Brunswick** (`21`, `4.2%`) represent mid- and Atlantic-tier markets.
- **Monthly Sales Volatility & Data Horizon (`Sum of Total Sales by Year and Month`):**
  - Monthly revenue fluctuated sharply across **2023–2025**, peaking near **`$76K`** (late 2023) and **`$60K`** (mid 2024) while dropping near **`$0K–$5K`** during off-peak troughs, before flattening out into sparse post-2025 entries.

---

## 4. Actionable Retail Recommendations
1. **De-Risk Category Concentration & Expand Cross-Sell Bundles:** With **Electronics** driving well over three-quarters of total `$663K` sales, a supplier disruption or demand dip in a single category exposes the entire top line. Launch structured cross-category attach offers (e.g., Furniture + Electronics home-office bundles targeting `Corporate` and `Small Business` segments) and track category-level `Total Profit` margins alongside revenue so volume growth does not erode gross profit.
2. **Protect Top Accounts & Smooth Regional/Seasonal Volatility:** Implement dedicated account-retention outreach for top-tier buyers (top 3 accounts alone represent `21.3%` of sales) while running targeted promotional campaigns in under-penetrated Prairie and Atlantic provinces (`Manitoba`, `Saskatchewan`, `Nova Scotia`, `New Brunswick`) during historical trough months to stabilize monthly cash flow and audit post-2025 date entries for forecasting hygiene.
