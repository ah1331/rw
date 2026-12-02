# Mall Customer Segmentation

**Unsupervised Learning — Practical Report 1**  


## Overview

This project applies unsupervised machine learning techniques to segment mall customers based on their purchasing behavior and income profile. Three clustering algorithms—**K-Means**, **Agglomerative Hierarchical Clustering**, and **DBSCAN**—are implemented, evaluated, and compared using internal cluster validation metrics to identify actionable customer segments.

---

## Dataset

- **Name:** Mall Customer Segmentation Data
- **Source:** [Kaggle — Customer Segmentation Tutorial in Python](https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-python)
- **File:** `Mall_Customers.csv` (200 records, 5 features)
- **Features:** `CustomerID`, `Gender`, `Age`, `Annual Income (k$)`, `Spending Score (1-100)`

### Preprocessing
- Dropped `CustomerID` as a non-informative identifier.
- Label-encoded `Gender`.
- Standardized `Age`, `Annual Income (k$)`, and `Spending Score (1-100)` using `StandardScaler`.
- Selected `Annual Income (k$)` and `Spending Score (1-100)` as the primary feature space for clustering.

---

## Methodology

### 1. K-Means Clustering
Partitions customers into $k$ clusters by minimizing within-cluster variance around centroids. Both the Elbow method and Silhouette analysis identified **`k = 5`** as the optimal number of clusters (Silhouette Score = `0.555`).

### 2. Agglomerative Hierarchical Clustering
Builds a bottom-up cluster hierarchy by iteratively merging the closest pairs using **Ward linkage**. Cutting the resulting dendrogram produced **`5` clusters** (Silhouette Score = `0.554`), with assignments differing from K-Means on only 4 customers.

### 3. DBSCAN
Groups dense regions of customers while flagging outliers as noise. Parameter tuning via the 4-NN distance plot and grid search selected **`eps = 0.4`** and **`min_samples = 5`**, yielding **`4` clusters** and **`15` noise points** (Silhouette Score = `0.478` excluding noise).

---

## Evaluation Results

| Algorithm | Clusters | Silhouette Score | Davies-Bouldin Index | Calinski-Harabasz Index |
|---|---:|---:|---:|---:|
| **K-Means** | 5 | **0.555** | **0.572** | **248.6** |
| Hierarchical (Ward) | 5 | 0.554 | 0.578 | 244.4 |
| DBSCAN | 4 | 0.478 | 0.591 | 146.9 |

**Recommendation:** **K-Means** achieved the strongest scores across all three validation metrics and is recommended for deployment due to its clear segment boundaries and fast assignment of new customers.

### Identified Customer Segments (K-Means)

| Segment | Profile | Suggested Marketing Strategy |
|---|---|---|
| **VIPs** | High Income, High Spenders | Exclusive VIP offers |
| **Careful Affluent** | High Income, Low Spenders | Premium brand offers |
| **Standard** | Average Income, Average Spenders | Loyalty points programs |
| **Impulsive / Value-Seekers** | Low Income, High Spenders | Budget combo deals |
| **Budget-Conscious** | Low Income, Low Spenders | Discount sales |

---

## Visualizations

### Exploratory Data Analysis
- **Feature Distributions:** ![Histograms](screenshots/histograms.png)
- **Correlation Heatmap:** ![Correlation Heatmap](screenshots/correlation_heatmap.png)
- **Pairplot:** ![Pairplot](screenshots/pairplot.png)

### Clustering & Model Evaluation
- **Elbow Method:** ![Elbow Method](screenshots/elbow.png)
- **Silhouette Score Analysis:** ![Silhouette Score](screenshots/silhouette.png)
- **K-Means Clusters:** ![K-Means Clusters](screenshots/kmeans_clusters.png)
- **Dendrogram (Ward Linkage):** ![Dendrogram](screenshots/dendrogram.png)
- **K-Means vs. Hierarchical Comparison:** ![K-Means vs Hierarchical](screenshots/kmeans_vs_hierarchical.png)
- **4-NN Distance Plot (DBSCAN `eps` Selection):** ![4-NN Distance Plot](screenshots/k_distance.png)
- **DBSCAN Clusters:** ![DBSCAN Clusters](screenshots/dbscan_clusters.png)
- **All Three Algorithms Comparison:** ![Algorithm Comparison](screenshots/algorithm_comparison.png)

---

## Tech Stack

- **Language & Environment:** Python, Jupyter Notebook
- **Data Manipulation:** pandas, NumPy
- **Visualization:** Matplotlib, Seaborn
- **Machine Learning:** scikit-learn, SciPy

---

## Project Structure

```text
UL_PR1/
├── Mall_Customers.csv   # Raw dataset
├── UL_PR1.ipynb         # Jupyter Notebook with full analysis and clustering
├── UL_PR1.html          # Static HTML export of the notebook
├── README.md            # Project documentation
└── screenshots/         # Generated EDA and clustering plots
```
