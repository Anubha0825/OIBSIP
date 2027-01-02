# Level 1 · Task 2: Customer Segmentation Analysis (RFM + K-Means)

Exploratory behavioral segmentation of e-commerce customers using **Recency, Frequency, and Monetary (RFM)** analysis, **log1p + StandardScaler** preprocessing, and **K-Means clustering** in Google Colab.

## Dataset
- **Source:** Kaggle *E-Commerce Data* / UCI Online Retail (`data.csv`, 541,909 raw rows across 8 columns; excluded from this folder due to file size).
- **Cleaned Scope:** 392,692 transaction rows and **4,338 unique customers** (`2010-12-01` to `2011-12-09`) after removing missing `CustomerID` records, cancelled invoices (`C...`), non-positive quantities/prices, and duplicates.
- **Reference Inspiration:** Data-cleaning context inspired by [FabienDaniel's Customer Segmentation notebook on Kaggle](https://www.kaggle.com/code/fabiendaniel/customer-segmentation).

## Methodology
1. **Inspection & Cleaning:** Parsed `InvoiceDate`, computed `Revenue = Quantity * UnitPrice`, and filtered invalid/cancelled records.
2. **Descriptive Metrics:** Computed customer-level **Average Purchase Value (APV)**, **Purchase Frequency**, and historical **CLV**.
3. **Normalization:** Built `Recency`, `Frequency`, and `Monetary`, applied `np.log1p`, and standardized with `StandardScaler`.
4. **Optimal K:** Evaluated inertia (Elbow Method) and silhouette scores for `K = 2..8`, selecting **`K = 4`**.
5. **Clustering & Profiling:** Fitted `KMeans(n_clusters=4, random_state=42, n_init=10)`, visualized scatter projections, and profiled segment means.

## Segment Summary (`K = 4`)

| Cluster | Segment Label | Customers | Avg Recency (Days) | Avg Frequency | Avg Monetary | Avg Purchase Value |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: |
| 0 | Champions / VIPs | 713 | 12.17 | 13.75 | 8,088.02 | 623.81 |
| 3 | Loyal / High-Value | 1,166 | 71.64 | 4.08 | 1,801.78 | 579.69 |
| 2 | Promising / Recent | 837 | 17.70 | 2.19 | 557.32 | 278.28 |
| 1 | At-Risk / Dormant | 1,622 | 181.51 | 1.32 | 341.00 | 282.45 |

## Recommended Marketing Actions
- **Champions / VIPs:** Protect retention with early product access, VIP perks, and referral programs; avoid unnecessary blanket discounts.
- **Loyal / High-Value:** Lift order cadence and basket size via replenishment reminders, bundles, and spend thresholds.
- **Promising / Recent:** Convert into repeat buyers with a 14–30 day onboarding sequence and second-order incentives.
- **At-Risk / Dormant:** Run time-boxed win-back offers or quick churn surveys; limit paid spend on long-inactive, low-value accounts.

## Files
- `Customer_Segmentation_KMeans.ipynb` — Complete Colab notebook with code, markdown observations, plots, and cluster profile.
- `README.md` — Project summary and results.
