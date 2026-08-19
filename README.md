# Customer Shopping Behavior Analysis

An end-to-end data analytics project exploring consumer shopping behavior to help a retail company improve sales, customer engagement, and marketing strategy.

<img width="1400" height="560" alt="image" src="https://github.com/user-attachments/assets/5c149523-e187-4b69-a6c5-a180d0536abc" />



## Business problem

A leading retail company wants to better understand its customers' shopping behavior in order to improve sales, customer satisfaction, and long-term loyalty. Management has noticed shifting purchasing patterns across demographics, product categories, and sales channels, and wants to identify which factors — discounts, reviews, seasonality, payment preferences — drive purchasing decisions and repeat business.

**Central question:** How can the company use its consumer shopping data to uncover behavioral trends, strengthen customer engagement, and optimize its marketing and product strategies?

## Dataset

`customer_shopping_behavior.csv` — 3,900 customer transactions with 18 fields:

| Field | Description |
|---|---|
| Customer ID, Age, Gender | Customer demographics |
| Item Purchased, Category, Size, Color | Product details |
| Purchase Amount (USD) | Transaction value |
| Location | Customer's state |
| Season | Season of purchase |
| Review Rating | Customer's rating (2.5–5.0) |
| Subscription Status | Whether customer is subscribed |
| Shipping Type | Delivery method chosen |
| Discount Applied, Promo Code Used | Promotion flags |
| Previous Purchases | Purchase history count |
| Payment Method | How the customer paid |
| Frequency of Purchases | How often the customer buys |

## Project workflow

1. **Business problem statement** — define objectives and key questions
2. **Data modelling & EDA (Python)** — clean, transform, and explore the raw dataset
3. **Data analysis (SQL)** — structure the data, simulate transactions, query for customer segments, loyalty, and purchase drivers
4. **Interactive dashboard (Power BI / Excel)** — visualize trends and KPIs for stakeholders
5. **Project report** — summarize findings and recommendations
6. **Presentation (Gamma AI)** — communicate insights to stakeholders
7. **GitHub repository** — publish all scripts, queries, and dashboard files

## Repository structure

```
├── data/
│   └── customer_shopping_behavior.csv
├── python/
│   └── eda_data_cleaning.ipynb
├── sql/
│   └── customer_analysis_queries.sql
├── dashboard/
│   └── Customer_Shopping_Dashboard.xlsx
├── report/
│   └── project_report.md
├── project_workflow.png
└── README.md
```

## Key metrics

- **Total customers:** 3,900
- **Total revenue:** $233,081
- **Average order value:** $59.76
- **Average review rating:** 3.75 / 5
- **Subscription rate:** 27%
- **Discount usage rate:** 43%

## Tools used

- **Python** (pandas, matplotlib) — data cleaning and exploratory analysis
- **SQL** — structured querying for segmentation and loyalty analysis
- **Power BI / Excel** — interactive dashboard and visual reporting
- **Gamma AI** — stakeholder presentation
- **GitHub** — version control and project publishing

## Getting started

1. Clone this repository
2. Open `python/eda_data_cleaning.ipynb` to review the data cleaning and exploration steps
3. Run the queries in `sql/customer_analysis_queries.sql` against a loaded copy of the dataset
4. Open `dashboard/Customer_Shopping_Dashboard.xlsx` in Excel, or import into Power BI Desktop for the interactive dashboard
5. See `report/project_report.md` for the full write-up of findings and recommendations

## Author

Add your name and contact/LinkedIn here.
