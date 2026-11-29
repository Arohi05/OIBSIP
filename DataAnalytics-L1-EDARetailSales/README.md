# Retail Sales EDA

**AICTE OIB-SIP | Data Analytics | Level 1, Task 1**
**Intern:** Arohi Bhatnagar

## Objective
Explore the retail sales data to understand how sales change over time, who the customers are, which product categories and products perform best, and what drives revenue, then turn the findings into practical recommendations.

## Dataset
- **Source:** Retail Sales Dataset on Kaggle (synthetic data) - https://www.kaggle.com/datasets/mohammadtalib786/retail-sales-dataset
- **Size:** 1,000 rows x 9 columns (dates from 1 Jan 2023 to 1 Jan 2024)
- **Key columns:** Date, Customer ID, Gender, Age, Product Category, Quantity, Price per Unit, Total Amount
- **Notes:** The data is synthetic. It has no product names, so a "product" in this analysis means a category and price-per-unit combination. The single day in January 2024 is left out of the monthly and quarterly charts.

## Approach
1. Loaded and inspected the data (shape, data types, missing values, duplicates)
2. Calculated summary statistics (mean, median, mode, standard deviation)
3. Analysed sales trends by month and quarter
4. Compared customers by gender and age group
5. Analysed product categories and the top 10 best-selling products
6. Checked correlations between the numeric columns
7. Compared category revenue month by month
8. Wrote conclusions and recommendations

## Key findings
- Total sales were about 456,000 across 1,000 transactions, with no missing values and no duplicate rows.
- The average Total Amount (456) is much higher than the median (135), so a few large purchases pull the average up.
- Sales peaked in May (53,150) and were lowest in September (23,620). Q4 was the strongest quarter (126,190) and Q3 the weakest (96,045).
- Customers are split almost evenly (510 female, 490 male). The 46-55 age group has the highest total spending (100,690), while the 18-25 group spends the most per customer (about 500).
- Electronics (156,905) and Clothing (155,580) earn the most revenue, and Clothing sells the most units (894). Beauty is the weakest category.
- Price per Unit has a strong correlation with Total Amount (0.85), Quantity a moderate one (0.37), and Age almost none.
- Electronics is the most variable category, with peaks in May, October and December.

## Results

### Monthly and quarterly sales
![Monthly sales](screenshots/monthly_sales.png)
![Quarterly sales](screenshots/quarterly_sales.png)

### Customer demographics
![Demographics](screenshots/demographics.png)

### Product analysis
![Categories](screenshots/categories.png)
![Top 10 products](screenshots/top10_products.png)

### Correlation and category by month
![Correlation](screenshots/correlation.png)
![Category by month](screenshots/category_by_month.png)

## Recommendations
1. Run targeted promotions in September, when sales are lowest across all three categories.
2. Stock up on and advertise Electronics before May, October and December.
3. Promote and bundle higher-priced items (300 and 500), which bring in most of the revenue.
4. Tailor marketing to the 46-55 age group (highest total spend) and the 18-25 age group (highest spend per customer).

## How to run
```bash
pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook Arohi_L1_T1.ipynb
```
Run all cells from the top. The dataset is in the `data` folder.

## Tools
Python, pandas, NumPy, Matplotlib, Seaborn, Jupyter Notebook
