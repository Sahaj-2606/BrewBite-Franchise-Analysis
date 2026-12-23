# BrewBite Franchise Profitability Analysis

Exploratory analysis of revenue, cost and profit across 50 BrewBite outlets in Bengaluru, using Python, pandas and Matplotlib.

## Questions
- Which outlets, areas, zones and store formats perform best?
- How did revenue and profit change month by month?
- Where does the money go?
- How do footfall and marketing spend relate to sales?

## Headline figures (January 2023 to August 2024)

| Metric | Value |
|---|---|
| Revenue | ₹100.88 crore |
| Profit | ₹40.92 crore |
| Overall profit margin | 40.6% |
| Orders | 39,96,511 |
| Footfall | 64,51,725 |

## Key findings
- **Uneven growth:** January to August revenue was 11.7% higher in 2024 than in 2023.
- **Costs:** COGS makes up 53.8% of total cost.
- **Formats:** Standalone stores earn the most total profit, while kiosks have the highest margin (57.7%).
- **Zones:** South brings in 44.2% of revenue and has 22 of the 50 outlets.
- **Risk:** 8 outlets had at least one loss-making month.
- **Relationships:** Orders track footfall (r = 0.97). Marketing spend correlates with revenue (r = 0.81), which does not show causation.

## Charts

### Revenue and profit trends
![Monthly revenue](images/monthly_revenue.png)
![Monthly profit](images/monthly_profit.png)

### Where the money comes from and goes
![Revenue share by zone](images/revenue_by_zone.png)
![Cost distribution](images/cost_distribution.png)

### Store formats and top outlets
![Profit by store format](images/profit_by_format.png)
![Top 10 outlets by profit](images/top_10_outlets.png)

## Dataset
`data/franchise_bangalore_profit.csv` has 1,000 rows and 21 columns, one row per outlet per month, with no missing values or duplicate rows.

| Group | Columns |
|---|---|
| Identifiers | `record_id`, `outlet_id`, `outlet_name` |
| Outlet | `area`, `zone`, `store_format`, `store_size_sqft`, `opening_year` |
| Activity | `month`, `footfall`, `orders`, `avg_order_value` |
| Money (₹) | `revenue`, `cogs`, `rent`, `salaries`, `marketing_spend`, `utilities`, `total_cost`, `profit`, `profit_margin_pct` |

`outlet_name` is not unique, so use `outlet_id` for outlet-level analysis.

## Project structure
```
├── data/           # source CSV
├── images/         # charts used in this README
├── notebooks/      # analysis notebook
├── requirements.txt
└── README.md
```

## Run it
Run these from the project folder:
```bash
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook notebooks/franchise_analysis.ipynb
```
