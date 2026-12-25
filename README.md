# Iris Dataset – Machine Learning Practice, Assignments and Mini Project

## Overview
This repository contains practice set, assignments, and a mini project based on the **Iris Flower Dataset**. It focuses on two unsupervised machine learning techniques:

- K-Means Clustering
- Principal Component Analysis (PCA)

The goal is to understand clustering, reduce dataset dimensions, visualize results, and compare predicted clusters with actual flower species.

## Dataset
**Dataset:** Iris Flower Dataset

The dataset contains 150 flower samples and four numerical features.

### Features
1. Sepal Length
2. Sepal Width
3. Petal Length
4. Petal Width

### Target Classes
- Setosa
- Versicolor
- Virginica

The dataset can be loaded directly using Scikit-learn, so a separate download is not required.

## Technologies and Libraries Used
- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Jupyter Notebook / Anaconda

## 1. Practice Set

### Question 1: Apply K-Means Clustering
- Load the Iris dataset.
- Apply K-Means clustering.
- Set the number of clusters to 3.
- Display the cluster centers.

### Question 2: Visualize Clusters
- Use Matplotlib to create a scatter plot.
- Display the clusters using different colors.

### Question 3: Apply PCA
- Standardize the dataset.
- Reduce the four features to two principal components.
- Display the transformed dataset.

### Question 4: Explained Variance Ratio
- Calculate the explained variance ratio.
- Understand how much information is retained by the two principal components.

## 2. Assignments

### Assignment 1: K-Means on Iris Dataset
- Load the Iris dataset.
- Apply K-Means clustering with 3 clusters.
- Display the predicted cluster labels.
- Visualize the clusters.

### Assignment 2: Dimensionality Reduction Using PCA
- Standardize the Iris dataset.
- Apply PCA to reduce the dataset to two dimensions.
- Display the transformed data.
- Print the explained variance ratio.

## 3. Mini Project 3: Iris Flower Clustering Project

### Objective
Perform unsupervised learning on the Iris dataset using K-Means clustering and compare the predicted clusters with the actual flower species.

### Tasks

**1. Apply K-Means**
- Load the Iris dataset.
- Apply K-Means with `k = 3`.
- Generate predicted cluster labels.

**2. Visualize Clusters**
- Create a scatter plot using Matplotlib.
- Display the predicted clusters in different colors.

**3. Compare Predicted Clusters with True Labels**
- Compare the actual species labels with the predicted cluster labels.
- Display the comparison using Pandas.

**4. Evaluate Clustering Performance**
- Calculate the Adjusted Rand Index (ARI).
- Use it to measure the similarity between actual labels and predicted clusters.

**5. Visualize Actual Labels vs Predicted Clusters**
- Create two scatter plots:
  - Actual Iris labels
  - Predicted K-Means clusters
- Compare the visual results.

## How to Run the Project

1. Install Python or Anaconda.
2. Open Jupyter Notebook or JupyterLab.
3. Create a new Python notebook.
4. Import the required libraries.
5. Run the code question by question.

### Install Required Libraries

```bash
pip install numpy pandas matplotlib scikit-learn
```

### Windows MKL Warning (Optional)

To avoid the K-Means memory warning on Windows, place these lines at the beginning of the notebook, before importing NumPy or Scikit-learn:

```python
import os
os.environ["OMP_NUM_THREADS"] = "1"
```

If the libraries have already been imported, restart the notebook kernel before running this code.

## Important Notes
- K-Means is an unsupervised machine learning algorithm.
- PCA is used for dimensionality reduction.
- Standardization is important before applying PCA.
- K-Means cluster numbers do not necessarily match the actual species label numbers.
- Adjusted Rand Index (ARI) is useful for evaluating clustering because it does not depend on the numerical cluster IDs.

## Conclusion
Through this practice set, assignments, and mini project, we learn how to apply K-Means clustering and PCA to the Iris dataset. We also learn how to visualize clusters, compare predicted results with actual labels, and evaluate clustering performance using ARI.

## Author
Machine Learning Practice – Iris Dataset
