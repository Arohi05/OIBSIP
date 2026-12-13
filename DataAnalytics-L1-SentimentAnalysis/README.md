# Level 1, Task 4: Sentiment Analysis

## Objective
Classify tweets about US airlines as positive, neutral or negative using TF-IDF features and machine learning.

## Dataset
- **Source:** Twitter US Airline Sentiment (Kaggle, CrowdFlower): https://www.kaggle.com/datasets/crowdflower/twitter-airline-sentiment
- **Size:** 14,640 tweets
- **Key columns:** text (the tweet), airline_sentiment (the label), airline

## Approach
1. Checked the class distribution (about 63% negative)
2. Cleaned the text (lowercase, remove links and mentions, stop words, stemming)
3. TF-IDF features (5,000 words and word pairs)
4. Trained Naive Bayes and Logistic Regression on an 80/20 stratified split
5. Word clouds and error analysis

## Key findings
- Negative tweets dominate the data: ___
- Neutral tweets are the hardest to classify

## Results
| Model | Accuracy | Macro F1 |
| --- | --- | --- |
| Naive Bayes | ___ | ___ |
| Logistic Regression | ___ | ___ |

## Recommendations / conclusion
Best model: ___. Real-world use: ___.

## How to run
1. Place the dataset file in the `data` folder.
2. Open `Arohi_L1_T4.ipynb` in Jupyter Notebook.
3. Choose Kernel, then Restart & Run All.

## Tools
Python, pandas, scikit-learn, nltk, wordcloud, matplotlib, seaborn, Jupyter Notebook
