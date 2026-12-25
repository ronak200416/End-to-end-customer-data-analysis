# End-to-End Customer Sales Data Analysis

![Python](https://img.shields.io/badge/Python-Pandas-3776AB?logo=python&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8.0-4479A1?logo=mysql&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?logo=powerbi&logoColor=black)
![Status](https://img.shields.io/badge/Records-3%2C900-10B981)

An end-to-end retail consumer behaviour and sales analytics project analyzing **3,900 customer transactions** totaling **$233,081 in revenue** across 50 U.S. states. The pipeline spans **Python (Pandas)** data cleaning & feature engineering, **MySQL** analytical querying (including window functions), an interactive **Power BI** dashboard, a **9-page PDF report**, and a **final presentation deck**.

---

## KPI Snapshot

| Metric | Value | Breakdown |
| :--- | :---: | :--- |
| **Total Customers** | **3,900** | Male: 2,652 (68.0%) · Female: 1,248 (32.0%) |
| **Total Revenue** | **$233,081** | Male: $157,890 (67.7%) · Female: $75,191 (32.3%) |
| **Average Purchase** | **$59.76** | Range: $20 – $100 · Median: $60.00 |
| **Average Rating** | **3.75 / 5.0** | 0 missing values after category-median imputation |
| **Active Subscribers** | **27.00%** | 1,053 Yes · 2,847 No |
| **Discounted Orders** | **43.00%** | 1,677 orders ($99,411 revenue) |

---

## Project Workflow

1. **Data Preparation (`Untitled.ipynb`)** — Loaded `customer_shopping_behavior.csv` (3,900 × 18), imputed **37 missing `Review Rating` values** with category-wise medians (`Clothing: 3.7`, `Accessories: 3.8`, `Footwear: 3.8`, `Outerwear: 3.8`), normalized headers to `snake_case`, engineered `age_group` (`pd.qcut` quartiles) and `purchase_frequency_days`, verified and dropped redundant `promo_code_used`, and exported `cleaned_data.csv` (3,900 × 19).
2. **SQL Business Analysis (`sql/customer_sales_analysis.sql`)** — Imported into `shopping.customer_data` and ran **9 analytical queries** covering gender revenue, high-spend discount users, top-rated products, Express vs. Standard shipping, subscriber spend, discounted revenue share (`SUM(SUM()) OVER ()`), top 3 products per category (`ROW_NUMBER() OVER (PARTITION BY ...)`), repeat-buyer subscription propensity, and age-group revenue share.
3. **Interactive Visualization (`Consumer_sales_analysis.pbix`)** — Built a monochrome Fluent2 Power BI dashboard (*Customer Purchase Trend*) with KPI callout cards, subscription donut chart, seasonal sales column chart, and category pie chart.
4. **Executive Deliverables** — Compiled the full findings into **[Consumer_Behaviour_Analysis_Report.pdf](Consumer_Behaviour_Analysis_Report.pdf)** (9-page PDF with visuals) and **[Final Report.pptx](Final%20Report.pptx)**.

---

## Visual Previews

### Power BI Dashboard Preview
![Power BI Dashboard](assets/powerbi_dashboard.png)

### Cross-Segment Insights Board
![Cross-Segment Insights](assets/eda_insights_charts.png)

### Data Cleaning Summary (Before vs. After)
![Before vs After Cleaning](assets/pipeline_before_after.png)

---

## Key Business Insights

- **Untapped Female Segment:** 100% of active subscribers (1,053/1,053) and 100% of discount users (1,677/1,677) are Male. Female shoppers have zero subscriptions/discounts despite a slightly higher average order value (**$60.25 vs. $59.54**).
- **Discount Leakage:** **839 customers** (50% of all discounted orders) used a promo code yet still spent above the $59.76 average ($60–$100), pointing to margin opportunity from minimum-spend thresholds.
- **Repeat Buyer Loyalty:** Customers with `> 5` previous purchases subscribe at **27.56%** (`958/3,476`) vs. **22.41%** (`95/424`) for newer buyers (**+5.15 pp**).
- **Category & Seasonality:** Clothing (44.7%) and Accessories (31.8%) drive 76.5% of revenue. While **Spring** leads order count (999), **Fall** leads revenue (**$60,018**, $61.56 AOV).
- **High-Rating vs. High-Revenue Items:** Top-rated products are `Gloves` (3.86), `Sandals` (3.84), `Boots` (3.82), `Hat` (3.80), and `Skirt` (3.78). Only `Hat` ranks Top 5 in both customer rating and discounted revenue ($4,596).

---

## Repository Structure

```text
end-to-end-customer-sales-analysis/
├── customer_shopping_behavior.csv          # Raw dataset (3,900 rows × 18 cols)
├── cleaned_data.csv                        # Cleaned dataset (3,900 rows × 19 cols)
├── Untitled.ipynb                          # Python (Pandas) cleaning & feature engineering
├── sql/
│   └── customer_sales_analysis.sql         # All 9 MySQL queries (incl. window functions)
├── Consumer_sales_analysis.pbix            # Power BI Desktop dashboard
├── Consumer_Behaviour_Analysis_Report.pdf  # 9-page executive report (PDF)
├── Final Report.pptx                       # Final presentation deck (PPTX)
├── assets/                                 # Visual previews rendered for README
│   ├── powerbi_dashboard.png
│   ├── eda_insights_charts.png
│   ├── pipeline_before_after.png
│   ├── mysql_queries_part1.png
│   └── mysql_queries_part2.png
└── README.md
```

---

## How to Reproduce

1. **Python Cleaning:** Open `Untitled.ipynb` in Jupyter Notebook / Lab and run all cells to regenerate `cleaned_data.csv`.
2. **MySQL Analysis:** Import `cleaned_data.csv` into MySQL as `shopping.customer_data` and execute `sql/customer_sales_analysis.sql`.
3. **Power BI Dashboard:** Open `Consumer_sales_analysis.pbix` in Power BI Desktop and refresh the data source path pointing to `cleaned_data.csv`.

---

## Author

**Ronak Mishra** — [GitHub (@ronak200416)](https://github.com/ronak200416)
