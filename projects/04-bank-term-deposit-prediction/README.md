# Bank Term Deposit Prediction

This project predicts whether a customer subscribes to a term deposit. It measures how predictive performance and feature rankings change when call duration is included. Duration is known after the call, so the experiment without duration is the relevant setup for pre-call scoring.

## Data and methods

The notebook uses the 11,162-row Bank Marketing CSV distributed by Janio Bachmann on Kaggle. It encodes the `deposit` target, creates an indicator for customers with no previous contact, and compares two feature sets on the same stratified 80/20 split with seed 42. The pipelines use median imputation and standardization for numeric features, and most-frequent imputation and one-hot encoding for categorical features. [Bank Marketing Dataset](https://www.kaggle.com/datasets/janiobachmann/bank-marketing-dataset)

The experiment runs 129 configurations per feature set, covering linear, polynomial, and RBF support vector machines, random forests, and gradient boosting. It reports accuracy, precision, recall, F1, and the absolute train–test accuracy gap. The comparison table shows the strongest F1 in each model family among configurations with an accuracy gap of at most 0.05. Tree importances and linear SVM coefficients are also examined.

## Coursework results

| Model | Accuracy without duration | F1 without duration | Accuracy with duration | F1 with duration |
| --- | ---: | ---: | ---: | ---: |
| Gradient boosting | 74.65% | 0.7055 | 86.65% | 0.8622 |
| Random forest | 73.04% | 0.6770 | 85.62% | 0.8544 |
| RBF SVM | 73.40% | 0.6751 | 85.62% | 0.8534 |
| Polynomial SVM | 73.18% | 0.6714 | 86.03% | 0.8560 |
| Linear SVM | 66.68% | 0.5430 | 83.12% | 0.8214 |

The coursework uses the same evaluation split to select configurations and report scores, which can make the reported performance optimistic. The feature-importance plots use the highest-F1 pipelines before the gap filter. The published notebook preserves that protocol and applies the random forest and gradient boosting seeds declared in the model grid. Rerun scores can differ from the archived results.

![Original gradient-boosting feature importances with call duration available](results/gradient-boosting-with-duration.png)

[Original importances without call duration](results/gradient-boosting-without-duration.png) · [Selected configurations without call duration](results/best_hyperparams_and_results_nd.csv) · [Full sweep without call duration](results/hyper_parameter_tuning_nd.csv) · [Top-feature comparison](results/top_features_comparison.csv)

## Run

Install the [shared dependencies](../../README.md#getting-started). Download Bank Marketing Dataset from the source above and place its comma-separated `bank.csv`, with a `deposit` column, at `dataset/bank.csv`. Start JupyterLab in this project directory and run [bank-term-deposit.ipynb](bank-term-deposit.ipynb) from top to bottom. The full grids can take several minutes. New CSVs are written to `outputs/` and the archived tables are under `results/`.
