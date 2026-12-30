# Social Anxiety Classification

This project compares binary classifiers for identifying anxiety scores of 6 or higher on a 1–10 scale. It also implements logistic regression with NumPy to examine how learning rate affects convergence.

## Data and methods

The coursework used 11,000 records with 18 predictors and an anxiety score. Predictors include demographic, lifestyle, physiological, and mental-health variables. The notebook maps yes/no fields to binary indicators, one-hot encodes gender and occupation, and fits a standard scaler on the training split for selected numeric fields. It uses an 80/20 train/test split with seed 42.

The classifiers are scikit-learn logistic regression, Gaussian naive Bayes, a linear SGD classifier with log loss, and NumPy logistic regression trained with batch gradient descent and binary cross-entropy. The learning-rate experiment uses 0.005, 0.01, and 0.1 for 2,000 epochs each. A separate two-feature illustration uses sleep hours and physical activity.

## Coursework results

| Model | Test accuracy | ROC AUC | Log loss |
| --- | ---: | ---: | ---: |
| scikit-learn logistic regression | 93.45% | 0.9537 | 0.1732 |
| Gaussian naive Bayes | 92.41% | 0.9485 | 0.2395 |
| SGD classifier | 93.68% | | |
| NumPy logistic regression | 93% (rounded in the saved report) | | |

The notebook reports precision, recall, and F1 for the logistic regression and naive Bayes models. ROC AUC and log loss for scikit-learn logistic regression are from a separate fit with the SAG solver. The test split contained 356 higher-score cases out of 2,200, so overall accuracy can mask missed cases. The NumPy model had 0.71 recall on that class in the saved run. The experiment used a single coursework split. The scores measure how well the models predict the dataset’s thresholded anxiety score. The dataset’s sampling provenance and clinical validity were outside the study.

![Original training loss curves for three gradient descent learning rates](results/gradient-descent-learning-curves.png)

## Run

Install the [shared dependencies](../../README.md#getting-started). Obtain the exact CSV from the course-linked source and save it locally as `dataset/enhanced_anxiety_dataset.csv`. Start JupyterLab in this project directory and run [social-anxiety.ipynb](social-anxiety.ipynb) from top to bottom. [Course dataset source](https://github.com/pxsa/anxiety-classification-ml/blob/main/data/enhanced_anxiety_dataset.csv)
