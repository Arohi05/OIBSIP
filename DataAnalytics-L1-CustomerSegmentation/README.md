# Task 2: Customer Segmentation Analysis

**Internship:** Oasis Infobyte, Data Analytics (Level 1, Task 2)
**Author:** Arohi Bhatnagar

## Objective
Group an online retailer's customers into distinct segments based on their buying behaviour, so each group can be targeted with a different marketing strategy.

## Dataset
[Online Retail dataset (UCI Machine Learning Repository)](https://archive.ics.uci.edu/dataset/352/online+retail): 541,909 transactions from a UK online retailer, December 2010 to December 2011.

The raw data is **not included** in this repository because of its size. To run the notebook, download the dataset from the link above, put `Online Retail.xlsx` in the `data` folder, and convert it once with: `python -c "import pandas as pd; pd.read_excel('data/Online Retail.xlsx').to_csv('data/online_retail.csv', index=False)"`

## Approach
1. **Cleaning:** removed rows with no CustomerID, duplicates, cancelled invoices and invalid quantities or prices (541,909 to 392,692 rows, 4,338 customers).
2. **Descriptive statistics:** average order value, purchase frequency and customer lifetime value.
3. **RFM features:** Recency (days since last purchase), Frequency (number of orders) and Monetary (total spend) for each customer.
4. **Scaling:** log transform to reduce skew, then StandardScaler.
5. **K-Means clustering:** chose K = 4 using the Elbow Method, checked with silhouette scores.
6. **Profiling:** described each cluster and recommended a marketing action.

## Key statistics
- 4,338 customers placed 18,532 orders, with total revenue of about £8.89 million.
- Average order value £479.56 (median £302.58), 4.27 orders per customer, simple customer lifetime value about £2,049.

## Results

| Segment | Customers | Avg Recency (days) | Avg Frequency | Avg Monetary | Share of revenue |
| --- | --- | --- | --- | --- | --- |
| **Champions** | 713 (16.4%) | 12 | 13.8 | £8,088 | 64.9% |
| **At-risk regulars** | 1,166 (26.9%) | 72 | 4.1 | £1,802 | 23.6% |
| **New / recent buyers** | 837 (19.3%) | 18 | 2.2 | £557 | 5.2% |
| **Lost customers** | 1,622 (37.4%) | 182 | 1.3 | £341 | 6.2% |

Champions are only 16% of customers but bring in about 65% of revenue.

### Scaling the features
![Log transform](screenshots/scaling_log_transform.png)

### Choosing K (Elbow Method)
![Elbow method](screenshots/elbow_method.png)

### Clusters
![RFM scatter plots](screenshots/rfm_scatter_plots.png)

### Customers per segment
![Customers per segment](screenshots/customers_per_segment.png)

## Marketing recommendations
- **Champions:** reward and protect them with VIP perks and early access, and avoid heavy discounts.
- **At-risk regulars:** top priority. Run a win-back campaign with personalised reminders and a time-limited offer.
- **New / recent buyers:** encourage a second purchase with welcome emails, incentives and bundles.
- **Lost customers:** low-cost reactivation email and a short survey. Do not over-invest.

## Limitations
- One year of data from a single UK retailer, with many wholesale customers.
- About 25% of rows had no CustomerID and were excluded.
- Segments use purchase behaviour (RFM) only.
- The silhouette score was highest at K = 2. K = 4 was chosen because it gives more useful segments.

## Files
- `Arohi_L1_T2.ipynb`: the full notebook with code and explanations
- `data/customer_segments.csv`: each customer's RFM values and segment
- `screenshots/`: charts from the notebook

## Tools
Python, pandas, NumPy, scikit-learn (KMeans, StandardScaler), matplotlib, seaborn, Jupyter Notebook
