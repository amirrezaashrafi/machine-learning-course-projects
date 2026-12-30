# Face Image Clustering with PCA

This project explores whether face images form compact clusters after projection into a PCA space. The notebook visualizes eigenfaces and compares K-means with Gaussian mixture models (GMMs) fitted by expectation-maximization.

## Data and methods

The notebook loads Labeled Faces in the Wild (LFW) with `fetch_lfw_people(min_faces_per_person=70, resize=0.4)`. The coursework subset contained 1,288 grayscale images at 50 × 37 pixels from seven identities. The notebook centers the flattened pixels and uses PCA to retain 90% of the variance. Identity labels are used during exploratory visualization. Model fitting uses the image features alone. [LFW dataset loader](https://scikit-learn.org/stable/modules/generated/sklearn.datasets.fetch_lfw_people.html)

The experiments sweep the number of K-means clusters, examine silhouettes across PCA dimensions, and fit GMMs with and without PCA. The notebook reports inertia, silhouette score, PCA reconstruction MSE, AIC, BIC, and average log-likelihood. These scores describe the fitted data. The notebook has no held-out identity evaluation, and raw AIC or BIC values for different PCA dimensionalities describe different feature spaces.

## Coursework results

- Retaining 90% of variance required **88** PCA components.
- On centered pixels, K-means with two clusters had a silhouette of **0.1166** in the reported cluster-count comparison. Using 10 PCA components and four clusters, the silhouette was **0.1307** and centered-pixel reconstruction MSE was **0.00818**.
- In the 88-component GMM sweep, BIC selected **3** components and AIC selected **17**. The broader GMM sweep's lowest recorded BIC came from the 40-component PCA representation with three diagonal-covariance mixture components.

![Original K-means inertia and silhouette plotted against the number of clusters](results/kmeans-inertia-and-silhouette.png)

[Original PCA explained-variance curve](results/pca-explained-variance.png) · [Original GMM AIC and BIC curves](results/gmm-information-criteria.png)

## Run

Install the [shared dependencies](../../README.md#getting-started), start JupyterLab in this project directory, and run [face-image-clustering.ipynb](face-image-clustering.ipynb) from top to bottom. The loader downloads and caches LFW on first use. The PCA and clustering sweeps can take several minutes. The notebook generates faces, eigenfaces, and reconstructions locally. The tracked figures contain aggregate curves.
