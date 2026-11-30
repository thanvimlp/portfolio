# Product Price Optimization

A machine learning project that predicts how many units a product might sell under different pricing conditions. It compares estimated gross profit across candidate prices so a pricing team can weigh sales volume against margin.

## Business question

Which of the prices tested for a product gives the highest estimated gross profit, given its unit cost, discount, competitor price, and promotional context?

## Data and method

The notebook analyzes **5,000 transactions with 24 source fields**. It uses product ID, category, brand, selling price, discount, competitor price, promotion status, season, holiday status, and marketing spend to predict **quantity sold**. The analysis checks missing values, prices, and unusual quantities, then one-hot encodes categorical features and uses a **70/30 random train/test split**.

The notebook compares Linear Regression, Decision Tree, Random Forest, Gradient Boosting, Support Vector Regression, XGBoost, and CatBoost. The table uses the saved outputs from the individual model evaluation cells.

| Model | Test MAE (units) | Test RMSE (units) | Test R² |
| --- | ---: | ---: | ---: |
| Linear Regression | 3.111 | 4.227 | 0.685 |
| Decision Tree | 3.417 | 4.645 | 0.619 |
| **Random Forest** | **2.932** | **3.915** | **0.730** |
| Gradient Boosting | 2.943 | 3.991 | 0.719 |
| Support Vector Regression | 2.976 | 4.036 | 0.713 |
| XGBoost | 2.974 | 4.014 | 0.716 |
| CatBoost | 2.927 | 3.923 | 0.728 |

Random Forest was used for scenario analysis. It had the lowest test RMSE and the highest test R² among these runs. CatBoost had a slightly lower test MAE. The original notebook also contains a manually entered comparison table with different figures, so use the individual evaluation cells for the results above.

## Worked pricing example

For **Earbuds Model 10 (P029)**, the notebook tested seven selling prices from **550 to 700** at a **22.2% discount**. It used a unit cost of **418.29** and a maximum retail price (MRP) of **731.95**. Under that scenario, **700** gave the highest estimated gross profit among the seven prices tested. The model projected approximately **19 units**, **10,585 in revenue**, and **2,455 in gross profit**, rounded from the notebook output. The notebook also tests alternative competitor prices.

For each scenario, the notebook calculates:

- **Effective selling price** = selling price × (1 − discount rate)
- **Estimated revenue** = effective selling price × predicted quantity
- **Estimated gross profit** = (effective selling price − unit cost) × predicted quantity

The gross profit estimate uses unit cost. The historical holdout scores measure demand prediction on this dataset. Scenario rankings depend on the candidate prices and assumptions and should be checked against actual sales before changing prices.

## Project files

- [Jupyter notebook](ProductPriceOptimization.ipynb) — Analysis, saved model results, and pricing scenarios. Individual-record preview outputs were removed for the public copy.
- [Project presentation](Product-Price-Optimization.pdf) — Nine-slide summary of the business problem, model, and scenario workflow.

## Run locally

Open the notebook in Jupyter with Python, pandas, NumPy, Matplotlib, Seaborn, scikit-learn, XGBoost, and CatBoost installed. Place an authorized copy of `product_price_optimization_5000_rows.csv` alongside the notebook and run from that folder. The source CSV was unavailable for this portfolio package, so the results above come from the saved outputs.
