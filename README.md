# Retail Sales & Profit Intelligence Studio

An end-to-end Business Intelligence project on retail sales data: data cleaning and integration, KPI analysis, data-mining models, and an interactive Streamlit dashboard.

Built as a Business Intelligence and Analytics mini project (B.Tech Computer Engineering, Year 3) by Vamshi Pottabatini, Archit Prabhu and Harshit Pandya.

![Monthly sales and profit trend](report_charts/01_monthly_trend.png)

## Highlights

- Integrates three sheets (Orders, Returns, People) covering 10,192 clean order lines from 2023 to 2026
- Tracks KPIs across category, region, segment, discount band and time
- Predicts loss-making order lines with a Decision Tree (95% accuracy, F1 = 0.85)
- Predicts order-line profit with Linear Regression (R² = 0.80 on the test split, 0.62 with 5-fold cross-validation)
- Segments customers with RFM and K-Means
- Forecasts monthly sales with a trend and seasonality regression (17.6% MAPE vs 24.4% for a seasonal naive baseline)

## Key findings

| Metric | Value |
|---|---|
| Total sales | $2,326,154 |
| Total profit | $292,273 |
| Profit margin | 12.6% |
| Orders | 5,111 |
| Return rate | 5.8% of orders |

- Technology is the most profitable category. Furniture sells well but has only a 2.6% margin.
- Tables, Bookcases and Supplies lose money overall.
- Discounts above 20% go with negative margins: -15.3% for 21-40% and -77.4% for 41-80%. This is an association in sample data, not proof of cause.
- The West region earns the most profit, but its return rate is about three times that of the other regions (15.1% of order lines vs 3.9-5.0%).
- Sales peak in November, December and September.

## Charts

| | |
|---|---|
| ![Profit by sub-category](report_charts/03_subcategory_profit.png) | ![Profit heatmap](report_charts/06_heatmap.png) |
| ![Return rate by region](report_charts/07_return_rate.png) | ![Customer segments](report_charts/09_clusters.png) |

## Dashboard

The Streamlit app has filters for date, region, category and segment, and six tabs: Overview, Sales & Profit, Customers, Returns, Prediction Models, and Data & Cleaning. You can also upload your own CSV or Excel file with the same columns.

## Project structure

| Path | Description |
|---|---|
| `Retail_Sales_Profit_Analysis.ipynb` | Full analysis: description, pre-processing, models, results, charts, conclusion |
| `app.py` | Streamlit dashboard |
| `data/superstore.xls` | Superstore workbook (Orders, Returns, People) |
| `report_charts/` | Exported charts |
| `.streamlit/config.toml` | Dashboard theme |

## Getting started

Requires Python 3.10 or newer. These commands are for Windows.

```bash
py -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
streamlit run app.py
```

The dashboard opens at http://localhost:8501. To run the analysis, open the notebook, select the `.venv` kernel and run all cells.

## Tech stack

Python, pandas, NumPy, scikit-learn, Matplotlib, Seaborn, Plotly, Streamlit

## Data

[Sample - Superstore](https://public.tableau.com/app/learn/sample-data) from Tableau Public. The company and its transactions are fictitious, and it is used here for learning purposes.
