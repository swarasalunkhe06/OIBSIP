# Task 5: Sales Prediction

Predicts product sales from TV, Radio and Newspaper advertising spend.

## Dataset
`Advertising.csv`: 200 records.

## Steps
- Exploratory analysis with pairplot, scatter plots and heatmap
- Linear Regression and Random Forest models
- Residual plot and feature importance

## Results
| Model | MAE | RMSE | R² |
|---|---|---|---|
| Linear Regression | 1.46 | 1.78 | 0.899 |
| Random Forest | 0.62 | 0.77 | 0.981 |

**Best model:** Random Forest. TV had the highest feature importance, while Radio had the largest linear coefficient.

## Tools
Python, pandas, NumPy, Matplotlib, Seaborn, scikit-learn

## How to run
Keep the CSV in the same folder, open `Sales Prediction using Python.ipynb` and run all cells.
