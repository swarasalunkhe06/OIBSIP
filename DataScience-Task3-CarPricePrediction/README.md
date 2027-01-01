# Task 3: Car Price Prediction

Predicts the selling price of used cars.

## Dataset
`CAR DETAILS FROM CAR DEKHO.csv`: 4,340 records, 3,577 after removing duplicates.

## Steps
- Data cleaning and feature engineering (brand, model, car age)
- Exploratory analysis and outlier analysis
- One-hot encoding
- Models trained on the log of the selling price

## Results
| Model | MAE (₹) | RMSE (₹) | R² |
|---|---|---|---|
| Linear Regression | 1,01,824 | 2,83,487 | 0.751 |
| Gradient Boosting | 1,13,897 | 3,19,100 | 0.684 |
| Random Forest | 1,19,521 | 3,29,568 | 0.663 |

**Best model:** Linear Regression. Car age was the most important feature.

## Tools
Python, pandas, NumPy, Matplotlib, Seaborn, scikit-learn

## How to run
Keep the CSV in the same folder, open `Car Price Prediction with Machine Learning.ipynb` and run all cells.
