# Level 2, Task 1: House Price Prediction

## Objective
Predict house prices from features such as area, rooms and amenities using linear regression, and evaluate how well the model works.

## Dataset
- **Source:** Housing Prices Dataset (Kaggle, yasserh): https://www.kaggle.com/datasets/yasserh/housing-prices-dataset
- **Size:** 545 rows, 13 columns
- **Key columns:** price, area, bedrooms, bathrooms, stories, parking, mainroad, guestroom, basement, hotwaterheating, airconditioning, prefarea, furnishingstatus

## Approach
1. Explored the data (no missing values; price is right-skewed)
2. One-hot encoded the categorical columns
3. Checked correlations
4. Trained Linear Regression on an 80/20 split
5. Analysed errors and coefficients, and compared with Ridge and Lasso

## Key findings
- Bathrooms, area and air conditioning have the strongest effect on price
- Unfurnished houses are predicted to cost less, and bedrooms has little effect
- The model underpredicts the most expensive houses

## Results
| Metric | Value |
| --- | --- |
| MSE | 1.75e12 |
| RMSE | 1,324,507 |
| R2 | 0.653 |

Ridge and Lasso gave almost the same results (R2 0.649 and 0.653), so regularisation did not improve the model.

## Recommendations / conclusion
The model explains about 65% of the variation in house prices, with a typical error of about 1.3 million. It can give a first estimate, but it lacks location and property age, so it should not replace a professional valuation.

## How to run
1. Place `Housing.csv` in the `data` folder.
2. Open `Arohi_L2_T1.ipynb` in Jupyter Notebook.
3. Choose Kernel, then Restart & Run All.

## Tools
Python, pandas, scikit-learn, matplotlib, seaborn, Jupyter Notebook
