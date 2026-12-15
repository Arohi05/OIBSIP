# Level 2, Task 4: Google Play Store Analysis

## Objective
Clean and analyse Google Play Store data: categories, ratings, size, pricing and user sentiment, and draw insights for a developer launching a new app.

## Dataset
- **Source:** Google Play Store Apps (Kaggle, lava18): https://www.kaggle.com/datasets/lava18/google-play-store-apps
- **Size:** About 10,800 app listings and about 64,000 user reviews (two CSV files)
- **Key columns:** App, Category, Rating, Reviews, Size, Installs, Type, Price; and for reviews: App, Translated_Review, Sentiment

## Approach
1. Cleaned installs, price, size, dates, duplicates and one broken row (9,659 unique apps left)
2. Category, rating, size and pricing analysis
3. VADER sentiment analysis of reviews, by category
4. One interactive plotly chart (screenshots/interactive_categories.html, download and open in a browser)
5. Three insights for a new developer

## Key findings
- FAMILY, GAME and TOOLS are the most crowded categories, and the top 5 categories hold 46.2% of all apps.
- Ratings are high everywhere (average 4.17), and app size has only a weak link with installs (correlation 0.31).
- 92.2% of apps are free. Paid apps mostly cost $1.49 to $4.99, and FAMILY, LIFESTYLE and GAME have the highest estimated revenue.
- About 68% of text reviews are positive, but SOCIAL and VIDEO_PLAYERS get the highest share of negative reviews (about 31%).

## Results
See the notebook and the screenshots folder for all charts.

## Recommendations / conclusion
A new developer should choose the category carefully, since FAMILY and GAME are crowded while smaller categories such as EVENTS have high ratings. Size matters little, so quality and reliability matter more. Free apps are the standard, so a paid app needs a clear reason, and the apps that people use every day (social, video) are the ones where users complain most.

## How to run
1. Place the dataset file in the `data` folder.
2. Open `Arohi_L2_T4.ipynb` in Jupyter Notebook.
3. Choose Kernel, then Restart & Run All.

## Tools
Python, pandas, numpy, matplotlib, seaborn, VADER (vaderSentiment), plotly, Jupyter Notebook
