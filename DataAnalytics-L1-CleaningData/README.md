# Task 3: Cleaning Data (Cafe Sales)

**Internship:** Oasis Infobyte, Data Analytics (Level 1, Task 3)
**Author:** Arohi Bhatnagar

## Objective
Clean a messy cafe sales dataset so it is ready for analysis, and explain every cleaning decision.

## Dataset
[Cafe Sales: Dirty Data for Cleaning Training (Kaggle)](https://www.kaggle.com/datasets/ahmedmohamed2003/cafe-sales-dirty-data-for-cleaning-training)
10,000 transactions, 8 columns. The data contains "ERROR" and "UNKNOWN" text, empty cells and wrongly typed columns.

## Approach
1. Checked data quality: nulls, "ERROR"/"UNKNOWN" cells, duplicates, data types.
2. Converted "ERROR" and "UNKNOWN" into real missing values (NaN).
3. Fixed data types: numbers as numeric, dates as datetime, IDs as text.
4. Recovered missing values exactly using `Total Spent = Quantity × Price Per Unit` and the fixed price of each item.
5. Dropped 6 rows missing both Item and Price. Filled missing Quantity with the median (3).
6. Labelled missing Item, Payment Method and Location as "Unknown". Left 460 missing Transaction Dates empty.
7. Checked duplicates (0) and outliers with the IQR rule (268 totals of 25, kept as valid).
8. Compared before and after, and saved the cleaned file.

## Before vs after

| | Before | After |
| --- | --- | --- |
| Rows | 10,000 | 9,994 |
| Empty cells | 6,826 | 460 (Transaction Date only) |
| "ERROR" cells | 1,622 | 0 |
| "UNKNOWN" cells | 1,634 | 0 |
| Duplicate rows | 0 | 0 |

## Limitations
- 32% of Payment Method and 40% of Location are "Unknown", so analysis by those columns is less reliable.
- Date-based analysis is limited to the 9,534 rows that have a date.
- Filling 23 missing Quantity values with the median assumes those orders were average-sized.

## Files
- `Arohi_L1_T3.ipynb`: the full notebook with code and explanations
- `data/dirty_cafe_sales.csv`: original data
- `data/cleaned_cafe_sales.csv`: cleaned data

## How to run
Install the libraries with `pip install pandas numpy jupyter`, start Jupyter with `jupyter notebook`, open `Arohi_L1_T3.ipynb` and choose Kernel, then Restart and Run All.

## Tools
Python, pandas, NumPy, Jupyter Notebook
