# Summary Report - Mall Shopper Profiling

## Business problem and dataset
The retail operations team of a large Indian mall chain (like Phoenix Marketcity / Nexus Malls) wants to understand the spending behaviour of its visitors, so it can redesign store layouts, plan promotional events and give personalised loyalty rewards. I used the **Mall Customer Segmentation** dataset from Kaggle, which has 200 customers with Gender, Age, Annual Income (k$) and Spending Score (1-100). The data is clean - no missing values and no duplicates - so the main work was feature selection, tuning the algorithms and explaining the clusters.

## Features used (2D vs 5D)
- **2D:** AnnualIncome + SpendingScore. The scatter plot of these two features already shows 5 clear groups, and they directly describe how much a customer earns and spends.
- **5D:** Age + AnnualIncome + SpendingScore + Gender_enc. This gives a richer view, but the silhouette score dropped from **0.555 (2D) to 0.314 (5D)**. Gender is only 0/1 and splits customers into male/female instead of shopping behaviour, and Age adds spread without clear groups.

So the 2D feature set was used for the main models. All features were scaled with StandardScaler because all three algorithms are distance-based.

## Algorithm performance

| Algorithm | Parameters | Clusters | Silhouette | Davies-Bouldin | Calinski-Harabasz | Noise % |
|---|---|---:|---:|---:|---:|---:|
| K-Means | k = 5 | 5 | 0.555 | 0.572 | 248.6 | 0 |
| Hierarchical | Ward, 5 clusters | 5 | 0.554 | 0.578 | 244.4 | 0 |
| DBSCAN | eps = 0.4, min_samples = 10 | 4 | 0.597 | 0.473 | 263.6 | 25.5 |

Both the elbow method and the silhouette score gave **k = 5**, and the dendrogram cut at distance 6.5 also gave 5 clusters. Hierarchical (Ward) agreed with K-Means on **98%** of customers. DBSCAN's metrics look best, but they are calculated on only 149 customers - it marked 25.5% as noise, including almost the whole Budget Shoppers group. So **K-Means is the best model** for the mall, because it gives compact, well-separated clusters while placing every shopper. It also gave the same result for 5 different random seeds (std = 0). This matches business intuition: the 5 groups seen in the scatter plot are exactly the 5 personas below.

## Shopper segments
- **Big Spenders (39):** ~33 years, high income (~87k) and high spending (~82). The most valuable premium-brand shoppers.
- **Young Aspirers (22):** ~25 years, low income (~26k) but very high spending (~79). Trend-driven young shoppers who spend more than they earn.
- **Average Shoppers (81):** ~43 years, middle income (~55k) and middle spending (~50). The largest, regular group of value-for-money shoppers.
- **Budget Shoppers (23):** ~45 years, low income (~26k) and low spending (~21). Price-sensitive shoppers who look for deals and discounts.
- **Careful Spenders (35):** ~41 years, high income (~88k) but low spending (~17). They can afford to spend but need a strong reason to do so.

## Next steps
- Collect more behavioural data: purchase categories from store bills, visit frequency from footfall sensors, and coupon / app usage from the loyalty app.
- Try semi-supervised methods once a few customers are labelled by the marketing team.
- Build a real-time persona tagging API for the mall app using the saved scaler and K-Means model (`classify_shopper()`), so every new member gets a persona and matching offers immediately.
