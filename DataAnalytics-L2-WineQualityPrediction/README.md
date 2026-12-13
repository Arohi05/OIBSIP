# Level 2, Task 2: Wine Quality Prediction

## Objective
Predict red wine quality (low, medium, high) from its chemical properties and compare Random Forest, SGD and SVC classifiers.

## Dataset
- **Source:** Wine Quality dataset, UCI Machine Learning Repository: https://archive.ics.uci.edu/dataset/186/wine+quality (red wine file)
- **Size:** 1,599 rows, 12 columns
- **Key columns:** 11 chemical measurements (fixed acidity, volatile acidity, citric acid, residual sugar, chlorides, sulfur dioxide, density, pH, sulphates, alcohol) and quality (3 to 8)

## Approach
1. Checked the class distribution (imbalanced: 82% of wines score 5 or 6)
2. Explored distributions and correlations
3. Grouped quality into low (3-5), medium (6) and high (7-8)
4. Stratified 80/20 split
5. Trained Random Forest, SGD and SVC and compared them

## Key findings
- Alcohol, sulphates and volatile acidity are the features most linked to quality
- The rare high-quality class is the hardest to predict
- Most mistakes are between neighbouring quality classes

## Results
| Model | Accuracy | Macro F1 |
| --- | --- | --- |
| Random Forest | 0.756 | 0.719 |
| SVC | 0.666 | 0.617 |
| SGD | 0.597 | 0.501 |

## Recommendations / conclusion
Random Forest is the most suitable model: it has the best accuracy and finds the most high-quality wines (recall 0.56). The dataset contains 240 duplicate rows, which may make the scores slightly optimistic.

## How to run
1. Place `winequality-red.csv` in the `data` folder.
2. Open `Arohi_L2_T2.ipynb` in Jupyter Notebook.
3. Choose Kernel, then Restart & Run All.

## Tools
Python, pandas, scikit-learn, matplotlib, seaborn, Jupyter Notebook
