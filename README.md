# ML Regression – Linear Regression Pipeline

Linear Regression on two datasets, following the assignment steps:
exploration → preprocessing → EDA → split → scaling/encoding → model → evaluation → visualization → conclusion.

| Dataset | Target | Test R² | RMSE |
|---|---|---|---|
| `Expanded_data_with_more_features.csv` (students) | `MathScore` | ~0.87 | ~5.45 |
| `house_data.csv` (bonus) | `price` | ~0.84 | ~81k |

## Structure
```
ML_Regression_Template.ipynb   # main notebook (already executed, outputs included)
Expanded_data_with_more_features.csv
house_data.csv
figures/                       # plots exported from the notebook
```

## Run
```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
jupyter notebook ML_Regression_Template.ipynb
```
