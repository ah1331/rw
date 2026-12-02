# UL PR 1 - Mall Customer Segmentation

Red & White Skill Education - Unsupervised Learning, Practical Report 1

In this project I grouped mall customers using three clustering algorithms and compared the results.

## Dataset

- **Name:** Mall Customer Segmentation Data
- **Source:** Kaggle - https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-python
- **File:** `Mall_Customers.csv` (200 rows, 5 columns)
- **Columns:** CustomerID, Gender, Age, Annual Income (k$), Spending Score (1-100)

CustomerID was dropped, Gender was label encoded and Age, Annual Income and Spending Score were scaled with StandardScaler. Annual Income and Spending Score were used for clustering.

## Algorithms Used

**1. K-Means**
Puts each customer in the cluster with the nearest centroid. The Elbow method and Silhouette score both gave k = 5 (silhouette = 0.555).

**2. Agglomerative Hierarchical Clustering**
Starts with every customer as a separate cluster and merges the closest groups step by step. Ward linkage was used and the dendrogram cut gave 5 clusters (silhouette = 0.554). Only 4 customers got a different group compared to K-Means.

**3. DBSCAN**
Forms clusters from dense areas and marks far away points as noise. eps = 0.4 and min_samples = 5 were selected using the 4-NN distance plot and a grid search. It found 4 clusters and 15 noise points (silhouette = 0.478 without noise).

## Results

| Algorithm | Clusters | Silhouette | Davies-Bouldin | Calinski-Harabasz |
|---|---|---|---|---|
| K-Means | 5 | 0.555 | 0.572 | 248.6 |
| Hierarchical (Ward) | 5 | 0.554 | 0.578 | 244.4 |
| DBSCAN | 4 | 0.478 | 0.591 | 146.9 |

K-Means gave the best result and is recommended because the segments are easy to explain and new customers can be assigned quickly.

**Customer segments (K-Means):**
- High Income, High Spenders - VIP offers
- High Income, Low Spenders - premium brand offers
- Average Income, Average Spenders - loyalty points
- Low Income, High Spenders - budget combo deals
- Low Income, Low Spenders - discount sales

## Screenshots

**Elbow Method**
![Elbow](screenshots/elbow.png)

**Silhouette Score**
![Silhouette](screenshots/silhouette.png)

**K-Means Clusters**
![K-Means](screenshots/kmeans_clusters.png)

**Dendrogram (Ward Linkage)**
![Dendrogram](screenshots/dendrogram.png)

**K-Means vs Hierarchical**
![Comparison](screenshots/kmeans_vs_hierarchical.png)

**4-NN Distance Plot (DBSCAN eps)**
![k-distance](screenshots/k_distance.png)

**DBSCAN Clusters**
![DBSCAN](screenshots/dbscan_clusters.png)

**All Three Algorithms**
![Algorithm comparison](screenshots/algorithm_comparison.png)

## Video

Video explanation: *add your video link here*

## Tools Used

Python, Jupyter Notebook, pandas, NumPy, Matplotlib, Seaborn, scikit-learn, SciPy

## Requirements

All libraries with versions are in `requirements.txt`.

```
pip install -r requirements.txt
```

## Files

- `UL_PR1.ipynb` - notebook with all tasks
- `UL_PR1.html` - HTML export of the notebook
- `Mall_Customers.csv` - dataset
- `screenshots/` - all main plots
- `requirements.txt` - libraries used
