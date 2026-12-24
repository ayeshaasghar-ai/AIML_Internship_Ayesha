# Week 1: Data Analysis and Preprocessing

**AI & Machine Learning Internship | Beginner Track**

## Overview

This folder contains my Week 1 internship tasks, focused on Python fundamentals, data analysis, data cleaning, visualization, and preprocessing.

The tasks were completed using the Student Performance Dataset (`student-mat.csv`) in Google Colab.

## Dataset Information

- **Dataset:** Student Performance Dataset
- **Source:** UCI Student Performance Dataset
- **Records:** 395 students
- **Features:** 33 columns
- **Target column:** G3 (final grade, ranging from 0 to 20)

## Tasks Completed

### Task 01: Data Loading and Exploration

- Loaded the dataset using Pandas.
- Explored the first and last records.
- Examined column names, data types, and dataset dimensions.
- Generated descriptive statistics.
- Identified important features related to student performance.

### Task 02: Data Cleaning

- Checked missing values and duplicate records.
- Verified data types.
- Inspected outliers using descriptive statistics and boxplots.
- Identified 38 students with G3 = 0 and retained these valid observations.
- Saved the cleaned dataset as `student_clean.csv`.

### Task 03: Data Visualization

Created seven visualizations using Matplotlib and Seaborn:

1. Histogram of final grades (G3).
2. Bar chart of students by gender.
3. Average final grade by study time.
4. Boxplot of final grades by past failures.
5. Scatter plot of G1 vs G3.
6. Correlation heatmap.
7. Supporting distribution/comparison chart.

Analyzed the visualizations to identify patterns and relationships affecting student performance.

### Task 04: Feature Engineering and Preprocessing

- Created a binary `pass_fail` target column.
- Applied one-hot encoding to categorical features.
- Separated independent features (X) and target (y).
- Removed G3 from X to prevent data leakage.
- Split the dataset into 80% training and 20% testing sets.
- Applied StandardScaler, fitted only on training data.
- Exported the processed training and testing datasets.

## Tools and Technologies

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Learning Outcomes

Through these tasks, I gained practical experience in:

- Loading and exploring datasets.
- Understanding data structures and descriptive statistics.
- Identifying missing values, duplicates, and outliers.
- Cleaning and preparing datasets.
- Creating meaningful data visualizations.
- Feature engineering and categorical encoding.
- Training and testing data preparation.
- Feature scaling and preventing data leakage.

## Conclusion

Week 1 provided a practical foundation in Python-based data analysis and preprocessing. These exercises strengthened my understanding of how raw datasets can be explored, cleaned, visualized, and prepared for machine learning applications.
