# Level 1, Task 4: Sentiment Analysis

## Objective
Classify tweets as negative, neutral or positive, compare two models, and find out what drives the sentiment.

## Dataset
- **Source:** Twitter airline sentiment tweets (Kaggle), saved as data/Tweets.csv
- **Size:** 14,640 tweets (negative 9,178, neutral 3,099, positive 2,363), 14,592 left after removing 188 duplicates
- **Key columns:** tweet text and the sentiment label

## Approach
1. Cleaned the tweets (lowercase, links, mentions and punctuation removed) and removed duplicates
2. Turned the text into numbers with TF-IDF
3. Trained and compared Naive Bayes and Logistic Regression
4. Compared accuracy and macro F1, looked at confusion matrices and word clouds, and checked the wrongly classified tweets

## Key findings
- Negative tweets dominate the data (9,178 of 14,640, about 63%), so accuracy alone can hide weak results on the smaller classes. I used macro F1 as well.
- Positive and neutral tweets are harder to classify than negative ones, because there are fewer of them.
- Logistic Regression was clearly better than Naive Bayes on both measures.

## Results
| Model | Accuracy | Macro F1 |
| --- | --- | --- |
| Naive Bayes | 0.743 | 0.602 |
| Logistic Regression | 0.787 | 0.705 |

## Recommendations / conclusion
Best model: Logistic Regression (accuracy 0.787, macro F1 0.705). Real-world use: a company could use it to sort incoming customer tweets and surface the negative ones first, so complaints get answered quickly. The model should be checked regularly, since it can misread sarcasm and mixed opinions.

## How to run
1. Place the dataset file in the `data` folder.
2. Open `Arohi_L1_T4.ipynb` in Jupyter Notebook.
3. Choose Kernel, then Restart & Run All.

## Tools
Python, pandas, scikit-learn, matplotlib, seaborn, wordcloud, Jupyter Notebook
