# Iris Species Classification with KNN

Classify iris flowers into three species with K-Nearest Neighbors. With K = 7 the model classifies 29 of 30 test flowers correctly (96.7% accuracy).

<p align="center">
  <img src="images/decision-boundary.png" alt="KNN decision boundary on petal length and petal width" width="600">
</p>
## Overview

The data is the classic Iris dataset with 150 flowers and 6 columns: an `Id`, four measurements in centimeters (sepal length, sepal width, petal length, petal width) and the species. There are 50 flowers of each species: Iris-setosa, Iris-versicolor and Iris-virginica. The features are standardized because KNN uses distances, and different values of K are compared.

## Results

Test set: 30 flowers (20% stratified split, `random_state=42`).

| K | Test accuracy |
|---|---|
| 1 | 0.967 |
| 3 | 0.933 |
| 5 | 0.933 |
| 7 | 0.967 |
| 9 | 0.967 |

The final model uses K = 7. Its confusion matrix shows one error: one Iris-virginica flower is predicted as Iris-versicolor. Iris-setosa is always classified correctly.

Limitation: the test set has only 30 flowers, so one prediction changes accuracy by 3.3 percentage points. K was chosen on the same test set, so the result is slightly optimistic. Cross-validation would give a more reliable estimate.

## Approach

- Drop the `Id` column and use the four measurements as features.
- Split the data into 80% training and 20% testing sets, stratified by species.
- Standardize the features with `StandardScaler` (fitted on the training data only).
- Train `KNeighborsClassifier` with K = 5, then compare K = 1, 3, 5, 7, 9 and plot accuracy for K from 1 to 15.
- Evaluate the final K = 7 model with accuracy, a confusion matrix and a classification report.
- Plot a 2D decision boundary with petal length and petal width.

<p align="center">
  <img src="images/accuracy-by-k.png" alt="Accuracy for K from 1 to 15" width="600">
</p>
## Project structure

```
.
├── data/
│   └── iris.csv
├── images/
│   ├── accuracy-by-k.png
│   └── decision-boundary.png
├── notebooks/
│   └── iris-species-classification.ipynb
├── LICENSE
├── README.md
└── requirements.txt
```

## Run locally

```bash
git clone https://github.com/anuragduttaind/iris-knn.git
cd iris-knn
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook notebooks/iris-species-classification.ipynb
```

## Tech stack

Python, pandas, NumPy, scikit-learn, Matplotlib, Jupyter
