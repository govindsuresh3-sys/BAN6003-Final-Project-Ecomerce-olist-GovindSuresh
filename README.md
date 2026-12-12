## Project Deliverables

- [Final Notebook](notebooks/olist_project_starter.ipynb)
- [HTML Report](reports/olist_final_report.html)
- [Final ABT](outputs/olist_final_abt.csv)
- [Data Dictionary](outputs/olist_data_dictionary.csv)
- [Model Metrics](outputs/olist_model_metrics.csv)



# Olist E-Commerce Business Analytics & Delivery Prediction

**Author:** Govind Suresh  
**Tools:** Python, SQL, Pandas, Scikit-learn, Power BI, DAX, Jupyter Notebook

## Project Overview

This project analyzes the Brazilian Olist e-commerce dataset to evaluate business performance, identify regional logistics challenges, and predict order delivery times.

The project combines data integration, exploratory data analysis, predictive modeling, and interactive business intelligence reporting to support data-driven business decisions.

## Power BI Dashboard

![Olist E-Commerce Dashboard](reports/olist_dashboard.png)

[Download Dashboard PDF](reports/Olist_Ecommerce_Analytics_Dashboard.pdf)

### Key Performance Indicators

| Metric | Result |
|---|---:|
| Total Orders | 25K |
| Total Payments | R$ 4.03M |
| Delivered Orders | 24K |
| Average Delivery Time | 12.0 days |
| On-Time Delivery Rate | 92.08% |
| Average Review Score | 4.10/5 |

The dashboard includes interactive date filtering, monthly order and payment trends, geographic order distribution, and regional delivery performance.

## Business Objectives

- Evaluate e-commerce sales and operational performance.
- Identify geographic differences in customer demand.
- Analyze regional delivery performance.
- Develop a predictive model for order delivery times.
- Translate analytical findings into actionable business recommendations.

## Data Preparation

- Integrated multiple relational datasets at the order level.
- Aggregated transactional records to prevent duplicate orders.
- Created an analytical base table containing 25,000 orders and 37 columns.
- Validated data quality and confirmed zero duplicate order IDs.
- Prepared a modeling dataset of 24,138 eligible orders.

## Predictive Modeling

A linear regression model was developed to estimate delivery times and evaluated against a baseline model using an 80/20 training and testing split.

| Evaluation Metric | Baseline | Linear Regression |
|---|---:|---:|
| MAE (Days) | 6.288 | 5.375 |
| RMSE (Days) | 9.534 | 8.644 |
| R-squared | — | 0.178 |

The linear regression model reduced mean absolute error by approximately 14.5% compared to the baseline.

Although the model improved predictive accuracy, its limited explanatory power suggests that additional logistics and operational variables could improve performance.

## Key Business Insights

- São Paulo represents the largest customer market, accounting for approximately 10,500 orders.
- Average delivery performance varies substantially across Brazilian states.
- Roraima and Amazonas experience average delivery times of approximately 27 and 25.5 days, respectively.
- Monthly order volume and payment values increased substantially throughout 2017.
- Despite a 92.08% on-time delivery rate, regional logistics challenges remain an opportunity for improvement.

## Business Recommendations

- Prioritize logistics improvements in regions with longer delivery times.
- Evaluate regional distribution and fulfillment strategies.
- Use historical demand patterns to support inventory and capacity planning.
- Incorporate additional transportation and geographic variables into future predictive models.
- Monitor operational KPIs through interactive business intelligence dashboards.

## Repository Structure

- `data/` — Source datasets
- `notebooks/` — Data preparation, analysis, and predictive modeling
- `outputs/` — Analytical base table, data dictionary, and model results
- `reports/` — Final reports and Power BI dashboard
- `requirements.txt` — Python dependencies

## Skills Demonstrated

- Data Cleaning and Transformation
- Relational Data Integration
- Exploratory Data Analysis
- Feature Engineering
- Predictive Modeling
- Model Evaluation
- Business Intelligence
- KPI Development
- Data Visualization
- Business Strategy and Recommendations

## Project Background

Originally developed as part of BAN 6003: Data Management and Analytics Integration during my MBA in Business Analytics at The University of Texas at San Antonio.

The project was subsequently expanded to include a Power BI dashboard for business performance monitoring and operational decision-making.

## Author

**Govind Suresh**  
MBA, Business Analytics | UTSA  
B.S., Biology | UTSA
