# Task 1: Iris Flower Classification

Predicts the species of an iris flower (Setosa, Versicolor or Virginica) from its sepal and petal measurements.

## Dataset
Built into scikit-learn (`load_iris`): 150 samples, 4 features.

## Steps
- Data checks and exploratory analysis
- Pairplot, box plots and correlation heatmap
- Logistic Regression, KNN and Decision Tree models

## Results
| Model | Test accuracy | 5-fold CV accuracy |
|---|---|---|
| KNN | 93.33% | 97.33% |
| Logistic Regression | 93.33% | 95.33% |
| Decision Tree | 93.33% | 95.33% |

**Best model:** KNN. Petal length and width separate the species best.

## Tools
Python, pandas, NumPy, Matplotlib, Seaborn, scikit-learn

## How to run
Open `Iris Flower Classification.ipynb` in Jupyter and run all cells.
