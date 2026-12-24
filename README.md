# E-Commerce Statistical Inference & Customer Segmentation (Online Retail II)

## Overview
An end-to-end statistical analysis and customer segmentation study on **1,067,371 e-commerce transactions** (UCI Online Retail II dataset). Rather than applying naive parametric assumptions to heavily right-skewed retail data, this project combines rigorous data auditing, non-parametric hypothesis testing, bootstrap confidence intervals, and variance-stabilized K-Means clustering.

## Key Findings
* **Data Hygiene & Anomaly Auditing:** Identified and removed **19,494** cancelled invoices, **33,757** exact duplicate rows, **243,007** guest checkouts lacking customer IDs, and non-product accounting codes (`POST`, `DOT`, `ADJUST`, `AMAZONFEE`).
* **Cross-Border Basket Economics:** International orders (`n = 3,332`) exhibit a median basket value of **£421.37** (IQR: £581.08) compared to **£295.05** (IQR: £313.44) for UK orders (`n = 36,197`). A two-sided **Mann-Whitney U test** (p = 6.15 × 10⁻¹⁴⁵) and **2,000-iteration bootstrap** confirm international baskets are **£108.60 to £145.30 higher** (95% CI).
* **RFM Customer Segmentation (`N = 5,852`):** Applying `log(1 + x)` transformation and Z-score standardization prior to K-Means clustering (`K = 4`, Silhouette = `0.3649`) uncovered four distinct cohorts:
  * **VIP / Wholesale Champions (20.3%):** Median recency of 17 days, 13 orders, **£4,907.60** spend.
  * **At-Risk Loyalists (24.8%):** Median recency of 184 days, 4 orders, **£1,452.64** spend.
  * **Active Growing Buyers (21.3%):** Median recency of 24 days, 3 orders, **£720.36** spend.
  * **One-Time / Dormant Shoppers (33.6%):** Median recency of 401 days, 1 order, **£275.64** spend.

## Tech Stack
* **Languages & Libraries:** Python, Pandas, NumPy, SciPy (`stats`), Scikit-Learn (`StandardScaler`, `KMeans`, `silhouette_score`), Matplotlib, Seaborn.
