Aim

To implement Principal Component Analysis (PCA) for dimensionality reduction and
data visualization using Python.

PCA

● Principal Component Analysis (PCA) is an unsupervised machine learning technique
used for dimensionality reduction.

● It transforms high-dimensional data into a lower-dimensional form while retaining most of
the important information.

● PCA works by finding new variables called principal components, which are linear
combinations of the original features.

● These components are arranged so that the first principal component captures maximum
variance, followed by the second.

● PCA helps in reducing computational complexity, removing redundant features,
improving visualization, and reducing noise.

● The algorithm requires standardizing the data so the mean is 0 and variance is 1 before
processing.

● It follows a step-by-step process of computing covariance, calculating eigenvalues, and
selecting top eigenvectors.

● The PCA output is a transformed dataset that represents the original data in a reduced
feature space.

Functions Used

● np.mean is used to center the data by subtracting the average from each feature.

● np.cov(X_meaned, rowvar=False) computes the covariance matrix to find relationships
between features.

● np.linalg.eigh(cov_mat) calculates the eigenvalues and eigenvectors specifically for
symmetric matrices.

● np.argsort(eigen_values)[::-1] sorts the variance magnitudes in descending order to
identify the most important components.

● np.dot(eigenvector_subset.transpose(), X_meaned.transpose()) projects the original
data into the new principal component space.

● pd.DataFrame(mat_reduced) converts the resulting numerical arrays into structured
tables for analysis.

● pd.concat([df1, df2], axis=1) merges the principal components with the target labels
horizontally.

● plt.figure(figsize=(8,8)) initializes the plotting area with specific dimensions for clarity.

● sns.scatterplot(data=principal__x, x='PC1', y='PC2', hue=y) visualizes the distribution
and clustering of different classes.

● plt.plot(pca.explained_variance_, marker='o') creates a scree plot to show the variance
captured by each component.

