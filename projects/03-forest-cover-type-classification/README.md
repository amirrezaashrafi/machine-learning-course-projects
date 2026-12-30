# Forest Cover Type Classification

This project predicts one of seven forest cover types from cartographic attributes. It compares model families and explores how class imbalance affects multiclass evaluation.

## Data and methods

The notebook loads UCI Covertype through scikit-learn. The dataset contains 581,012 observations and 54 predictors, including terrain measurements and binary wilderness and soil indicators. The notebook drops selected features and makes a stratified 60/20/20 train/validation/test split with seed 42. It fits interquartile-range clipping bounds on training data and applies them to each split. Where used, standardization is fitted within model pipelines. [UCI Covertype](https://archive.ics.uci.edu/dataset/31/covertype), [scikit-learn loader](https://scikit-learn.org/stable/modules/generated/sklearn.datasets.fetch_covtype.html)

The workflow compares k-nearest neighbors across values of k, decision trees across maximum depths, linear discriminant analysis (LDA), and a random forest grid. The forest configuration is selected by validation macro F1. The LDA experiment also tries training-set undersampling, including a cap of three times the smallest class count.

## Coursework results

| Model | Configuration | Test accuracy | Test macro F1 |
| --- | --- | ---: | ---: |
| Random forest | 300 trees, unrestricted depth | 95.08% | 0.9197 |
| k-nearest neighbors | k = 5 | 92.36% | 0.8682 |
| Decision tree | Maximum depth 20 | 89.90% | 0.8442 |
| LDA | Standardized features | 68.53% | 0.5032 |

The notebook also reports per-class precision and recall, weighted averages, and confusion matrices. Macro F1 weights each class equally and exposes performance on rare classes. Historical LDA undersampling output used different evaluation set sizes than the main comparison, so its scores are excluded from the table. The random split estimates performance within this dataset. Transfer to new geographic areas was outside the experiment.

![Original k-nearest-neighbor confusion matrix on the test split](results/knn-test-confusion-matrix.png)

[Original decision-tree depth sweep](results/decision-tree-depth-sweep.png)

## Run

Install the [shared dependencies](../../README.md#getting-started), start JupyterLab in this project directory, and run [forest-cover-type.ipynb](forest-cover-type.ipynb) from top to bottom. The loader downloads and caches Covertype on first use. The full k-NN and random forest sweeps over 581,012 observations require substantial CPU time and memory.
