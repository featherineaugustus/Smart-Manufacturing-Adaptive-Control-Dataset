# Smart-Manufacturing-Adaptive-Control-Dataset

A check of whether this Kaggle dataset can be used for predictive maintenance.

**Data:** [Smart Manufacturing Adaptive Control Dataset on Kaggle](https://www.kaggle.com/datasets/programmer3/smart-manufacturing-adaptive-control-dataset), included as `smart_manufacturing_dataset.csv`.

## Comments and thoughts

Predictive maintenance is a very interesting field, but there is a lack of public datasets to work on. This EDA looks at whether this one is viable.

The task is to predict `System_Status`, which has three classes: `Needs Maintenance`, `Unstable` and `Stable`.

**Verdict: no usable signal was found, and the data appears to be randomly generated. It is not suitable for this classification task.**

## Evidence

3,423 rows, 99 machines, 17 features, no missing values or duplicates.

| Check | Result |
|---|---|
| Class counts | Exactly 1,141 each |
| Continuous features | All close to flat (uniform) distributions |
| Largest correlation between any two features | 0.063 |
| Features that differ between classes | None, after correcting for 17 tests |
| XGBoost, macro F1 (random / by machine) | 0.329 / 0.331 |
| Random forest, macro F1 (random / by machine) | 0.336 / 0.329 |
| Random forest on shuffled labels (10 runs) | 0.302 to 0.350 |

Scores come from 5-fold cross-validation. The models do no better than when the labels are shuffled, and the t-SNE plot shows no grouping by class.

Real process data would normally show related variables and uneven classes. This is evidence that the data is synthetic, not proof: the source would need to confirm it. The checks also cover single rows only. The data has no timestamps, so patterns over time cannot be examined.

## Run it

```bash
pip install -r requirements.txt
jupyter notebook main_eda.ipynb
```
