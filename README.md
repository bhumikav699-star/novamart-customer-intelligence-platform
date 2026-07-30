# NovaMart Customer Intelligence & Churn Prediction Platform

An end-to-end analytics case study built on real Brazilian e-commerce transaction data — covering SQL data modeling, customer segmentation, machine learning, NLP, time-series forecasting, and a self-built Generative AI insight layer.

**Live dashboard preview:**

!![alt text](dashboard-1.png)

---

## The Business Problem

NovaMart *(fictional client name used for this case study)* is a growing online retailer that, like many marketplaces, is seeing strong revenue growth but doesn't understand **why customers leave after their first purchase, which customers are worth protecting, or what its own review data is telling it.** This project was built to answer exactly that — using the real [Olist Brazilian E-Commerce dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) (~100,000 orders, 93,000+ customers, Sept 2016 – Aug 2018) as a stand-in for NovaMart's own transaction history.

## Key Findings

- **93,358 unique customers** generated **R$11.59M** in revenue across **96,000+ orders**, at an average order value of **R$120.15**.
- **Retention, not acquisition, is the core problem.** Only **3% of customers (2,774)** are genuine repeat buyers ("Loyal Customers"); the other 97% either bought once recently (54%) or haven't returned in 350+ days (40%).
- **A leakage-free Random Forest model** (ROC-AUC 0.64) shows that purchase frequency and spend alone are weak churn predictors once recency is deliberately excluded — meaning **recency is the dominant, honest signal** for churn, not a red herring baked into the model.
- **Review sentiment is an early warning sign for churn.** Customers who left negative reviews churned at **82.7%**, versus **70.3%** for positive reviewers — a 12-point gap linking customer experience directly to retention risk.
- **An ARIMA forecast** projects **~R$2.3M in revenue over the next 3 months**, based on 23 months of transaction history.
- A **Generative AI layer** (Gemini API) auto-writes an executive summary and specific, numbers-grounded recommendations directly from the pipeline's output — see [`executive_summary.md`](executive_summary.md).

## Tech Stack

| Layer | Tools |
|---|---|
| Data & SQL | DuckDB, SQL (joins, CTEs, window functions) |
| Analysis & ML | Python — Pandas, NumPy, Scikit-learn, Statsmodels |
| NLP | Hugging Face Transformers (multilingual BERT sentiment model) |
| Generative AI | Google Gemini API |
| BI & Reporting | Power BI, Microsoft Excel (PivotTables) |

## Project Pipeline

1. **Data ingestion** — loaded 7 relational Olist CSVs into DuckDB.
2. **SQL analysis** — joins/CTEs to build monthly revenue trends and a Recency-Frequency-Monetary (RFM) table per customer.
3. **Cleaning & EDA** — filtered to delivered orders, engineered a delivery-time feature, validated data quality.
4. **Customer segmentation** — K-Means clustering (k=4, chosen via the elbow method) on scaled RFM features, yielding four behavior-based segments.
5. **Churn prediction** — a Random Forest classifier trained *without* recency as a feature, to avoid target leakage from the churn definition itself (>180 days since last order).
6. **Revenue forecasting** — an ARIMA(1,1,1) time-series model projecting the next 3 months of revenue.
7. **Review sentiment analysis** — a multilingual BERT model scored ~500 customer reviews, then linked sentiment back to churn outcomes.
8. **AI executive summary** — Gemini API generates a narrative summary and recommendations directly from the pipeline's live metrics.
9. **Reporting** — results exported to Excel (PivotTables) and Power BI (interactive dashboard).

## A Note on Methodology: Avoiding Data Leakage

Churn is defined as "no purchase in the last 180 days" — a rule based on `recency_days`. Feeding `recency_days` back into the churn model as a predictive feature would let the model simply re-read its own label, producing a misleadingly perfect score. This model deliberately excludes it, training only on `frequency` and `monetary`. The resulting ROC-AUC (0.64) is modest by design — an honest measurement of what frequency and spend alone can predict, rather than an inflated number that wouldn't hold up under scrutiny.

## Repository Structure

```
├── notebooks/
│   └── analysis.ipynb              # Full pipeline: SQL, EDA, ML, NLP, forecasting, GenAI
├── powerbi/
│   └── NovaMart_Dashboard.pbix     # Interactive Power BI dashboard
├── excel/
│   └── Customer_Analytics_KPI.xlsx # Exported data + PivotTables
├── assets/
│   └── dashboard_screenshot.png    # Dashboard preview image
├── executive_summary.md            # AI-generated executive summary (Gemini API)
└── README.md
```

## How to Reproduce

1. Download the source data from [Kaggle: Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce).
2. Place the CSVs in a `data/` folder alongside the notebook.
3. Run `notebooks/analysis.ipynb` top to bottom (Python 3.10+, see notebook for package requirements: `duckdb`, `pandas`, `scikit-learn`, `statsmodels`, `transformers`, `torch`, `google-generativeai`).
4. Open `powerbi/NovaMart_Dashboard.pbix` in Power BI Desktop and refresh the data source to point at your local `excel/Customer_Analytics_KPI.xlsx`.

## Data Source & Credit

Data: [Olist Store — Brazilian E-Commerce Public Dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce), made publicly available on Kaggle. All company/business framing ("NovaMart") is a fictional wrapper created for this case study; the underlying transaction data is real.

## Future Improvements

This project intentionally stayed focused on the customer/retention story rather than covering every possible angle of the dataset. Natural next steps: revenue breakdowns by product category and geography, delivery performance analysis, and payment method trends.

## Author

**Bhumika Verma**
[LinkedIn](https://linkedin.com/in/bhumika-verma-ba19a7314) · [GitHub](https://github.com/bhumikav699-star)
