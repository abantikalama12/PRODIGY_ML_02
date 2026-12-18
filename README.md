# Task 02: Customer Segmentation using K-Means Clustering

ProDigy Infotech Machine Learning Internship

## Objective
Group customers of a retail store into segments using K-means clustering.

## Dataset
[Mall Customer Segmentation Data (Kaggle)](https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-python)
Download `Mall_Customers.csv` and put it in the same folder as the notebook. The dataset is not included in this repository.

## Method
- The dataset has no detailed purchase history, so annual income and spending score (1-100) were used to represent purchasing behaviour.
- The number of clusters (k) was tested from 2 to 10 using inertia and silhouette score.
- k = 5 was chosen because it had the highest silhouette score (0.555).

## Results
200 customers were grouped into 5 segments:

| Cluster | Customer type | Customers | Suggested strategy |
|---|---|---|---|
| 0 | Average income, average spending | 81 | Loyalty offers |
| 1 | High income, high spending | 39 | Premium products and rewards |
| 2 | Low income, high spending | 22 | Discounts and value deals |
| 3 | High income, low spending | 35 | Targeted promotions to raise spending |
| 4 | Low income, low spending | 23 | Budget offers |

![Customer segments](customer_clusters.png)

## How to run
```
pip install pandas numpy scikit-learn matplotlib
```
Open `Kmean_Clustering_Model.ipynb` and run all cells.
