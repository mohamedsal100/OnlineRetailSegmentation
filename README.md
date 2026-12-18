# Customer Segmentation with RFM and K-Means

Groups the customers of a UK online retailer into four segments from their purchase history (Recency, Frequency, Monetary value), so that marketing can treat a loyal high spender differently from a customer who has stopped buying.

## Data

[Online Retail dataset](https://archive.ics.uci.edu/dataset/352/online+retail) (UCI): 541,909 invoice lines of a UK-based online retailer, from 1 Dec 2010 to 9 Dec 2011. The file is included in this repo (`Online Retail- sql practise.xlsx`).

## Method

1. **Cleaning.** Dropped 5,268 duplicate rows, rows without a `CustomerID` (about 25%, they cannot be linked to a customer), and returns or free items (`Quantity <= 0` or `UnitPrice <= 0`). 392,692 lines and **4,338 customers** remain.
2. **RFM features** per customer, measured at a snapshot date of 10 Dec 2011:
   - **Recency:** days since the last purchase.
   - **Frequency:** number of distinct invoices.
   - **Monetary:** total spent (`Quantity x UnitPrice`).
3. **Scaling** with `StandardScaler`.
4. **K-Means** with `k = 4`: in the elbow plot below the inertia drops quickly up to 3 to 4 clusters and flattens after that.
5. **Interpretation.** Segment names were given by hand after reading the mean RFM of each cluster. A 2D PCA is used only to visualise them.

![Elbow plot](images/elbow.png)

## Results

Silhouette score for `k = 4`: **0.616**.

| Segment | Customers | Share of customers | Share of revenue | Avg. recency (days) | Avg. invoices | Avg. spend |
|---|---|---|---|---|---|---|
| Regular customers | 3,054 | 70.4% | 46.5% | 44 | 3.7 | 1,354 |
| Lost / at-risk | 1,067 | 24.6% | 5.7% | 248 | 1.6 | 479 |
| Loyal high-value | 204 | 4.7% | 29.1% | 16 | 22.3 | 12,691 |
| VIP / champions | 13 | 0.3% | 18.6% | 7 | 82.5 | 127,188 |

![Customer segments in PCA space](images/pca_clusters.png)

What it shows:

- **217 customers (5%) bring 48% of the revenue.** The 13 VIP customers alone bring almost 19%.
- **A quarter of the customers are at risk.** They bought about 1.6 times and their last purchase was about 8 months before the snapshot, so a win-back campaign targets a group that produces little revenue today.
- The large "regular" group has bought recently (44 days on average) but only about 4 times, so it is the main target for loyalty offers.

## Limitations

- **RFM values are very skewed and were not log-transformed.** A few extreme customers sit far from everyone else and form the two small clusters (VIP and loyal high-value).
- **The silhouette score is flattered by those outliers.** It is highest for `k = 2` (0.90) because a handful of very large customers are far from the rest. With log-transformed RFM the score for `k = 4` is about 0.34, which means moderate separation. Treat 0.62 as "the clusters are distinct", not as proof of strong structure.
- Segment names are a judgement made from cluster means, not a validated labelling.
- Customers without an ID (about 25% of the lines) are not segmented.

## Run

```bash
pip install pandas numpy scikit-learn seaborn matplotlib openpyxl jupyter
jupyter notebook customer_segmentation.ipynb
```

The notebook reads the Excel file from a local path, so change the path in the second cell to `Online Retail- sql practise.xlsx`.
