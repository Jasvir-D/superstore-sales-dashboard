# Superstore Sales Performance Dashboard

An end-to-end analysis of a US retail store's sales and profit, built with Python, SQL (SQLite) and Tableau Public.

**Live dashboard:** [View on Tableau Public](https://public.tableau.com/app/profile/kid.dev/viz/SuperstoreSalesPerformance_17967297278740/SalesDashboard)

![Dashboard](images/dashboard.png)

## Business question

The store grows every year, but its profit margin is only 12.5%. **Where is profit being lost, and what can the business change?**

## Data

- Sample Superstore dataset: 9,994 order lines, 5,009 orders, 793 customers, 1,862 products
- Order dates from January 2015 to December 2018
- Currency: US dollars

## Tools

| Step | Tool |
|---|---|
| Loading and cleaning | Python (pandas) in Jupyter, VS Code |
| Analysis | SQL on SQLite |
| Dashboard | Tableau Public |

## Approach

1. **Load and clean** the data, tidy column names and convert dates, then store it in a SQLite database (`notebooks/01_load_data.ipynb`).
2. **Check data quality** for missing values, duplicates, impossible values and date logic (`notebooks/02_data_quality.ipynb`).
3. **Write KPI queries** for sales, profit and margin by category, region, sub-category, year, month and discount level (`notebooks/03_kpi_queries.ipynb`).
4. **Export** one enriched table and build an interactive dashboard in Tableau with year and region filters.

## Key findings

| Measure | Value |
|---|---|
| Total sales | $2,297,201 |
| Total profit | $286,397 |
| Profit margin | 12.5% |
| Average order value | $458.61 |

1. **Discounts above 20% lose money.** Margin is 29.5% on undiscounted lines, 11.9% at 1-20% discount, -15.3% at 21-40% and -77.4% above 40%. The 1,393 lines discounted above 20% made up about 16% of sales but lost about $135K, which is equal to nearly half of the total profit.
2. **Furniture earns almost nothing.** Its margin is 2.5%, against about 17% for both Technology and Office Supplies. Tables (-$17.7K) and Bookcases (-$3.5K) lose money overall.
3. **The Central region is the weakest.** Its margin is 7.9%, against 14.9% in the West.

## Suggestions

- Cap discounts at around 20% unless a manager approves, and review the products that are discounted most often.
- Review pricing and discount rules for Tables and Bookcases.
- Look into why Central discounts or costs are higher than in the West.

These findings show a strong link between deep discounts and losses. They do not prove cause, since products and customers that receive large discounts may differ in other ways. A next step would be to test discount caps on a small number of products.

## Data notes

- 11 rows have a missing postal code (all in Burlington, Vermont). The field is not used in the analysis.
- One order contains a repeated line item. It was kept, since it changes no result.
- 1,871 rows (about 19%) have negative profit. They are real data and are analysed, not removed.

## Project structure

```
superstore-dashboard/
├── README.md
├── data/
│   ├── superstore.csv
│   └── exports/orders_for_tableau.csv
├── notebooks/
│   ├── 01_load_data.ipynb
│   ├── 02_data_quality.ipynb
│   └── 03_kpi_queries.ipynb
├── tableau/
└── images/dashboard.png
```

## How to reproduce

1. Install Python and run `pip install pandas jupyter ipykernel`.
2. Put `superstore.csv` in `data/`.
3. Run the notebooks in order.
4. Open `data/exports/orders_for_tableau.csv` in Tableau Public.
