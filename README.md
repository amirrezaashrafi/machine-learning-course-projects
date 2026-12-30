# Machine Learning Course Projects

Four notebook-based coursework projects covering binary classification, unsupervised image clustering, and imbalanced multiclass classification. Each project includes the original experimental workflow, dataset setup, and selected coursework results.

| Project | Problem | Methods |
| --- | --- | --- |
| [01 · Social Anxiety Classification](projects/01-social-anxiety-classification/) | Predict whether an anxiety score is at least 6 from demographic, lifestyle, and symptom features. | Logistic regression in NumPy and scikit-learn, Gaussian naive Bayes, and stochastic gradient descent |
| [02 · Face Image Clustering](projects/02-face-image-clustering/) | Explore how latent dimensionality affects the structure of unlabeled face images. | PCA and eigenfaces, K-means, and Gaussian mixture models fitted by expectation-maximization |
| [03 · Forest Cover Type Classification](projects/03-forest-cover-type-classification/) | Predict one of seven forest cover types from cartographic attributes. | k-nearest neighbors, decision trees, LDA, random forests, and training-set undersampling |
| [04 · Bank Term Deposit Prediction](projects/04-bank-term-deposit-prediction/) | Predict deposit subscription and measure the effect of including call duration. | Linear, polynomial, and RBF SVMs, random forests, and gradient boosting |

## Getting started

Clone the repository and create a Python 3.11 environment.

~~~sh
git clone https://github.com/amirrezaashrafi/machine-learning-course-projects.git
cd machine-learning-course-projects
python -m venv .venv
~~~

Activate the environment in PowerShell with `.\.venv\Scripts\Activate.ps1` or in a POSIX shell with `source .venv/bin/activate`. Then install the shared dependencies.

~~~sh
python -m pip install -r requirements.txt
~~~

Follow the dataset instructions for the project you want to run. From that project directory, start JupyterLab with `jupyter lab` and run the notebook from top to bottom with the Python 3 kernel. The first run of a scikit-learn dataset loader may need network access. The two CSV-based notebooks expect a local `dataset/` directory under their project.

## Repository layout

~~~text
.
├── README.md
├── requirements.txt
├── .gitignore
└── projects/
    ├── 01-social-anxiety-classification/
    ├── 02-face-image-clustering/
    ├── 03-forest-cover-type-classification/
    └── 04-bank-term-deposit-prediction/
~~~

Each project contains a README, a notebook, and selected aggregate figures under `results/`. The bank project also contains the original aggregate CSV exports. Figures and tables in the result sections come from the coursework. Raw datasets, face images and reconstructions, saved notebook outputs, assignment materials, submission reports, and working copies are omitted.

## Validation

The notebooks were tested in a fresh Python 3.11 environment using the shared requirements. Social Anxiety Classification and Face Image Clustering ran end to end and reproduced the headline results to the precision reported in their project READMEs. Forest Cover Type Classification passed with a stratified sample of 12,000 Covertype rows and its original model grids. Bank Term Deposit Prediction passed on all 11,162 records with one configuration per model family in each duration setting, including the CSV exports. The full forest run and full bank grids are represented by the archived coursework results. The two scikit-learn dataset tests used local caches.

## Author

Amirreza Ashrafi · [GitHub](https://github.com/amirrezaashrafi)
