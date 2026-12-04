# Mall Shopper Segmentation

**Unsupervised Learning — Practical Exam (Set B)**  
*Mall Shopper Profiling*

## Overview

This project applies unsupervised machine learning techniques to segment mall visitors into actionable shopper personas based on their income and spending behavior. Three clustering algorithms—**K-Means**, **Agglomerative Hierarchical Clustering**, and **DBSCAN**—are implemented, evaluated, and compared using internal cluster validation metrics, and the resulting personas are translated into retail strategies for large Indian mall chains (such as Phoenix Marketcity / Nexus Malls).

---

## Dataset

- **Name:** Mall Customer Segmentation Data
- **Source:** [Kaggle — Customer Segmentation Tutorial in Python](https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-python)
- **File:** `Mall_Customers.csv` (200 records, 5 features; no missing values or duplicates)
- **Features:** `CustomerID`, `Gender`, `Age`, `Annual Income (k$)`, `Spending Score (1-100)`

### Preprocessing & Feature Selection
- Standardized numeric features using `StandardScaler` (saved as `mall_scaler.pkl`).
- Compared a **2D feature set** (`AnnualIncome`, `SpendingScore`) against a **5D feature set** (`Age`, `AnnualIncome`, `SpendingScore`, encoded `Gender`), where the Silhouette Score dropped from **`0.555` (2D)** to **`0.314` (5D)**.
- Selected the **2D feature space** (`AnnualIncome` and `SpendingScore`) for the primary models, as it directly captures purchasing power and behavior with five clearly separable groups.

---

## Methodology

### 1. K-Means Clustering
Partitions shoppers into $k$ clusters by minimizing within-cluster variance around centroids. Both the Elbow method and Silhouette analysis identified **`k = 5`** as optimal (Silhouette Score = `0.555`), with consistent results across random seeds (`std = 0`). The final model is saved as `mall_segmentation_model.pkl`.

### 2. Agglomerative Hierarchical Clustering
Builds a bottom-up cluster hierarchy by iteratively merging the closest pairs using **Ward linkage**. Cutting the dendrogram at distance `6.5` produced **`5` clusters** (Silhouette Score = `0.554`), agreeing with K-Means on **98%** of shoppers.

### 3. DBSCAN
Groups dense regions of shoppers while flagging sparse points as noise. Using a k-NN distance plot and grid search, **`eps = 0.4`** and **`min_samples = 10`** were selected, yielding **`4` clusters** and **`25.5%` noise** (51 shoppers out of 200, including most of the Budget Shoppers group), with a Silhouette Score of `0.597` computed on the remaining 149 non-noise shoppers.

---

## Evaluation Results

| Algorithm | Parameters | Clusters | Silhouette Score | Davies-Bouldin Index | Calinski-Harabasz Index | Noise % |
|---|---|---:|---:|---:|---:|---:|
| **K-Means** | `k = 5` | 5 | **0.555** | **0.572** | **248.6** | 0.0% |
| Hierarchical (Ward) | `n_clusters = 5` | 5 | 0.554 | 0.578 | 244.4 | 0.0% |
| DBSCAN | `eps = 0.4, min_samples = 10` | 4 | 0.597 | 0.473 | 263.6 | 25.5% |

**Recommendation:** **K-Means** is selected as the final model for deployment. Although DBSCAN's internal metrics appear higher, they are evaluated only on 149 shoppers after excluding 25.5% as noise. K-Means assigns every shopper cleanly, remains stable across seeds, and matches Hierarchical Clustering on 98% of records.

### Identified Shopper Personas (K-Means)

| Persona | Count | Profile | Retail & Marketing Strategy |
|---|---:|---|---|
| **Big Spenders** | 39 | ~33 yrs, high income (~87k), high spending (~82) | Premium lounge with luxury brand pop-ups, VIP loyalty tier |
| **Young Aspirers** | 22 | ~25 yrs, low income (~26k), high spending (~79) | Trendy fast-fashion zone, student offers, and EMI through the mall app |
| **Average Shoppers** | 81 | ~43 yrs, mid income (~55k), mid spending (~50) | Festive events and points-based loyalty card |
| **Budget Shoppers** | 23 | ~45 yrs, low income (~26k), low spending (~21) | Value stores near entrances, ₹50-off coupons, and BOGO deals |
| **Careful Spenders** | 35 | ~41 yrs, high income (~88k), low spending (~17) | Personal shopping assistance and personalized premium offers |

---

## Visualizations

### Exploratory Data Analysis
- **Feature Distributions:** ![Histograms](screenshots/histograms.png)
- **Feature Boxplots:** ![Boxplots](screenshots/boxplots.png)
- **Gender Distribution & Summary:** ![Gender Count](screenshots/gender_count.png) ![Gender Summary](screenshots/gender_summary.png)
- **Age vs. Spending:** ![Age Scatter](screenshots/age_scatter.png)
- **Correlation Heatmap:** ![Correlation Heatmap](screenshots/correlation_heatmap.png)
- **Annual Income vs. Spending Score:** ![Income vs Spending](screenshots/income_vs_spending.png)

### Clustering & Model Evaluation
- **Elbow Method & Silhouette Score:** ![Elbow & Silhouette](screenshots/elbow_silhouette.png)
- **K-Means Clusters:** ![K-Means Clusters](screenshots/kmeans_clusters.png)
- **K-Means (5D PCA Projection & Age View):** ![K-Means 5D PCA](screenshots/kmeans_5d_pca.png) ![K-Means Age](screenshots/kmeans_age.png)
- **Dendrogram (Full & Cut Line):** ![Full Dendrogram](screenshots/dendrogram_full.png) ![Dendrogram Cut](screenshots/dendrogram_cut.png)
- **Hierarchical Clusters:** ![Hierarchical Clusters](screenshots/hierarchical_clusters.png)
- **k-NN Distance Plot:** ![k-NN Distance](screenshots/knn_distance.png)
- **DBSCAN Grid Search Heatmap:** ![DBSCAN Grid Search](screenshots/dbscan_grid_heatmap.png)
- **DBSCAN Clusters:** ![DBSCAN Clusters](screenshots/dbscan_clusters.png)

---

