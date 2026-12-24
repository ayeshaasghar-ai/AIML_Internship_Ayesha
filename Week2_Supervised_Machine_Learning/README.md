# Week 2: Supervised Machine Learning

**AI & Machine Learning Internship | Beginner Track**

## Overview

This folder contains my Week 2 internship tasks focused on implementing supervised machine learning algorithms using Python and Scikit-learn.

All tasks were implemented and evaluated using Google Colab.

## Tasks Completed

### Task 05: Linear Regression

- **Dataset:** California Housing
- **Algorithm:** Linear Regression
- **Train-Test Split:** 80/20
- **Evaluation Metrics:** MAE, MSE, RMSE, R²
- **Visualization:** Actual vs Predicted graph

**Results:**

| Metric | Score |
|---|---:|
| MAE | 0.5332 |
| MSE | 0.5559 |
| RMSE | 0.7456 |
| R² | 0.5758 |

### Task 06: Logistic Regression

- **Dataset:** Breast Cancer Wisconsin
- **Algorithm:** Logistic Regression
- **Train-Test Split:** 80/20
- **Feature Scaling:** StandardScaler
- **Visualization:** Confusion Matrix

**Results:**

| Metric | Score |
|---|---:|
| Accuracy | 97.37% |
| Precision | 97.22% |
| Recall | 98.59% |
| F1-score | 97.90% |

### Task 07: K-Nearest Neighbors (KNN)

- **Dataset:** Iris
- **Algorithm:** K-Nearest Neighbors
- **Train-Test Split:** 80/20
- **Feature Scaling:** StandardScaler
- **K Values Tested:** 3, 5, 7, 9
- **Visualization:** Accuracy comparison graph

**Results:**

All four K values achieved 100% testing accuracy. Therefore, no single K value was uniquely best based on accuracy.

### Task 08: Decision Tree Classification

- **Dataset:** Wine
- **Algorithm:** Decision Tree Classifier
- **Train-Test Split:** 80/20
- **Maximum Depths Tested:** 2, 3, 5
- **Evaluation:** Training accuracy, testing accuracy, confusion matrix
- **Visualization:** Decision Tree diagram

**Results:**

| Maximum Depth | Training Accuracy | Testing Accuracy |
|---|---:|---:|
| 2 | 93.66% | 86.11% |
| 3 | 99.30% | 94.44% |
| 5 | 100% | 94.44% |

Depth 3 was selected because it achieved the same testing accuracy as depth 5 with a smaller training-testing accuracy gap.

## Tools and Technologies

- Python
- Google Colab
- Pandas
- Matplotlib
- Scikit-learn

## Repository Structure

```text
Week2_Supervised_Machine_Learning/
│
├── Task05_Linear_Regression.ipynb
├── Task06_Logistic_Regression.ipynb
├── Task07_KNN_Classification.ipynb
├── Task08_Decision_Tree.ipynb
├── README.md
│
└── Screenshots/
    ├── Task05_Regression_Metrics.png
    ├── Task05_Actual_vs_Predicted.png
    ├── Task06_Classification_Metrics.png
    ├── Task06_Confusion_Matrix.png
    ├── Task07_KNN_Accuracy_Table.png
    ├── Task07_KNN_Accuracy_Graph.png
    ├── Task08_Accuracy_Comparison.png
    ├── Task08_Confusion_Matrix.png
    └── Task08_Decision_Tree_Visualization.png
```

## Learning Outcomes

Through these tasks, I gained practical experience in:

- Understanding supervised machine learning.
- Loading and exploring datasets.
- Splitting datasets into training and testing sets.
- Training regression and classification models.
- Applying feature scaling.
- Evaluating model performance using different metrics.
- Understanding confusion matrices.
- Visualizing model predictions and decision trees.
- Identifying possible overfitting.

## Conclusion

All four Week 2 tasks were successfully completed. These exercises strengthened my understanding of supervised machine learning algorithms, model evaluation, and data visualization using Python and Scikit-learn.
