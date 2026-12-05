# Titanic Survival Prediction

Predicts whether a Titanic passenger survived, based on class, sex, age, family aboard, fare and port of embarkation.

- **Dataset:** [Titanic (Kaggle competition)](https://www.kaggle.com/competitions/titanic): 891 training passengers
- **Model:** `LogisticRegression`
- **Notebook:** [titanic_logistic_regression.ipynb](titanic_logistic_regression.ipynb)

## Steps
- Filled missing `Age` with the median and `Embarked` with the mode
- One-hot encoded `Sex`, `Embarked`, `Pclass`; standard-scaled `Age`, `SibSp`, `Parch`, `Fare`
- 80/20 train-test split

## Results (test set, 179 passengers)

| Metric | Value |
|---|---|
| Accuracy | **81.0%** |

The notebook ends with a prediction for a new passenger.

## How to run

Built on Kaggle; the notebook reads data from `/kaggle/input/...`. Run it on Kaggle with the dataset attached, or download the CSV and change the `pd.read_csv(...)` path.

```bash
pip install pandas numpy scikit-learn jupyter
jupyter notebook
```

**Tech stack:** Python · Pandas · NumPy · scikit-learn

## Author

**Raj Rathore** · AI Engineer | Data Analyst · [LinkedIn](https://www.linkedin.com/in/raj-rathore-b776b1311) · [Kaggle](https://www.kaggle.com/rathor8454123)
