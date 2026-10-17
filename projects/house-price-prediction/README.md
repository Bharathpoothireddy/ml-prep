# House Price Prediction — Mini Project

## Business Problem
Help a real-estate agency price listings accurately.

## Approach
1. EDA on 1000+ house records
2. Data cleaning (missing values, duplicates)
3. Feature engineering (log-target, engineered features, VIF)
4. Model comparison: Linear vs Ridge vs Lasso
5. Residual analysis
6. Business interpretation

## Results
| Model | Test RMSE | Test R² |
|---|---|---|
| Linear | 29798.7921 | 0.8681 |
| Ridge (α=0.1) | 29799.1184 | 0.8681 |
| Lasso (α=0.1) | 29798.7805 | 0.8681 |

**Best model:** Lasso (α=0.1) — balanced bias-variance.

## Business Insight
Model predicts prices within ~$23,221 (7.88% of average price). 
Primary drivers: area, location_score. 
Suitable for initial listing estimates; not final pricing.

## Files
- `house-price-prediction.ipynb` — full walkthrough
- `data/house_prices.csv` — synthetic dataset
