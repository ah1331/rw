# Mall Shopper Segmentation - Unsupervised Learning

**Practical Exam (Set B) - Mall Shopper Profiling**

## Overview
This project groups mall visitors into shopper personas using three unsupervised clustering algorithms - **K-Means**, **Agglomerative Hierarchical Clustering** and **DBSCAN**. The clusters are compared with internal metrics and turned into retail strategies for a mall like Phoenix Marketcity / Nexus Malls.

## Dataset
- **Name:** Mall Customer Segmentation Data
- **Link:** https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-python
- **Rows:** 200 customers
- **Columns:** CustomerID, Gender, Age, Annual Income (k$), Spending Score (1-100)

## Files
| File | Description |
|---|---|
| `MallShopperSegmentation_UnsupervisedLearning.ipynb` | Full executed notebook (EDA, feature engineering, K-Means, Hierarchical, DBSCAN, comparison, pipeline) |
| `Mall_Customers.csv` | Dataset |
| `mall_scaler.pkl` | Saved StandardScaler (AnnualIncome, SpendingScore) |
| `mall_segmentation_model.pkl` | Saved K-Means model (k = 5) |
| `summary_report.md` | Short summary report |
| `requirements.txt` | Python libraries |
| `screenshots/` | Plots from the notebook |

## How to run
```bash
git clone https://github.com/<your-username>/mall-shopper-segmentation-unsupervised-learning.git
cd mall-shopper-segmentation-unsupervised-learning
pip install -r requirements.txt
jupyter notebook MallShopperSegmentation_UnsupervisedLearning.ipynb
```
Keep `Mall_Customers.csv` in the same folder as the notebook and run all cells.

## Results

| Algorithm | Clusters | Silhouette | Davies-Bouldin | Calinski-Harabasz | Noise % |
|---|---:|---:|---:|---:|---:|
| **K-Means (k=5)** | 5 | 0.555 | 0.572 | 248.6 | 0 |
| Hierarchical (Ward) | 5 | 0.554 | 0.578 | 244.4 | 0 |
| DBSCAN (eps=0.4, min_samples=10) | 4 | 0.597 | 0.473 | 263.6 | 25.5 |

**K-Means** is selected as the final model. DBSCAN's scores look higher only because 25.5% of shoppers were removed as noise. K-Means and Hierarchical agree on 98% of customers, and K-Means is stable across random seeds.

## Shopper Personas
| Persona | Profile | Strategy |
|---|---|---|
| **Big Spenders** | ~33 yrs, high income, high spending | Premium lounge with luxury brand pop-ups, VIP loyalty tier |
| **Young Aspirers** | ~25 yrs, low income, high spending | Trendy fast-fashion zone, student offers and EMI through the mall app |
| **Average Shoppers** | ~43 yrs, mid income, mid spending | Festive events and points-based loyalty card |
| **Budget Shoppers** | ~45 yrs, low income, low spending | Value stores near entrances, ₹50-off coupons and BOGO deals |
| **Careful Spenders** | ~41 yrs, high income, low spending | Personal shopping assistance and personalised premium offers |

## Screenshots
**Annual Income vs Spending Score**
![Income vs Spending](screenshots/income_vs_spending.png)

**Elbow Method & Silhouette Score**
![Elbow](screenshots/elbow_silhouette.png)

**K-Means Clusters**
![K-Means](screenshots/kmeans_clusters.png)

**Dendrogram with Cut Line**
![Dendrogram](screenshots/dendrogram_cut.png)

**Hierarchical Clusters**
![Hierarchical](screenshots/hierarchical_clusters.png)

**k-NN Distance Plot**
![kNN](screenshots/knn_distance.png)

**DBSCAN Grid Search**
![DBSCAN Grid](screenshots/dbscan_grid_heatmap.png)

**DBSCAN Clusters**
![DBSCAN](screenshots/dbscan_clusters.png)

## Video
Video explanation: [Add your video link here](https://drive.google.com/)
