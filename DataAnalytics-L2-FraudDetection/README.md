# Level 2, Task 3: Credit Card Fraud Detection

## Objective
Detect fraudulent credit card transactions in a heavily imbalanced dataset, and compare models with metrics that suit imbalanced data.

## Dataset
- **Source:** Credit Card Fraud Detection (Kaggle, ULB): https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud. The file creditcard.csv (144 MB) is NOT in this repo because it is too large for GitHub. Download it from Kaggle and place it in the data folder.
- **Size:** 284,807 transactions, 492 fraud (about 0.17%)
- **Key columns:** Time, V1 to V28 (anonymised), Amount, Class (1 = fraud)

## Approach
1. Measured the class imbalance
2. Explored amounts and time of day
3. Explained why accuracy is misleading
4. Stratified 80/20 split
5. Logistic Regression with SMOTE, and Random Forest with class weights
6. Evaluated with precision, recall, F1, AUC-ROC and average precision
7. Feature importance and scalability discussion

## Key findings
- Only 0.173% of transactions are fraud, so a model that always predicts "normal" is 99.83% accurate but catches no fraud
- Fraud is more common at night (the fraud rate is highest around hour 2, at 1.71%) and often involves very small amounts, but amount and time alone cannot identify it
- The most important features are the anonymised V14, V10 and V4

## Results
| Model | Precision | Recall | F1 | AUC-ROC |
| --- | --- | --- | --- | --- |
| Logistic Regression + SMOTE | 0.055 | 0.918 | 0.104 | 0.971 |
| Random Forest | 0.823 | 0.806 | 0.814 | 0.976 |

Logistic Regression with SMOTE caught 90 of 98 frauds in the test set but raised 1,536 false alarms. Random Forest caught 79 of 98 with only 17 false alarms.

## Recommendations / conclusion
Best model: Random Forest, because it has the best balance of precision and recall. Logistic Regression with SMOTE finds more fraud but its precision is far too low to be practical. A real system would tune the decision threshold using the precision-recall curve.

## How to run
1. Place the dataset file in the `data` folder.
2. Open `Arohi_L2_T3.ipynb` in Jupyter Notebook.
3. Choose Kernel, then Restart & Run All.

## Tools
Python, pandas, scikit-learn, imbalanced-learn (SMOTE), matplotlib, seaborn, Jupyter Notebook
