# AI & Machine Learning Internship — Week 1

**Participant:** Ayesha<br>
**Company:** QONKAR Technologies Pvt Ltd<br>
**Track:** Beginner<br>
**Week 1 Duration:** 10 – 19 December 2026<br>
**Platform:** Google Colab<br>

---

## 📌 Overview

This repository contains my Week 1 submission for the AI & Machine Learning Internship (Beginner Track) conducted by **QONKAR Technologies Pvt Ltd**, hosted at **QUEST Nawabshah**, in collaboration with **Skill Set Go EduTech**.

The goal of Week 1 was to build foundational skills in Python, data analysis, and data preprocessing using the **Student Performance Dataset (`student-mat.csv`)**.

All tasks were completed in **Google Colab** using **Pandas, NumPy, Matplotlib, Seaborn, and Scikit-learn**.

---

## ✅ Tasks Completed

### 🔹 Task 01 — Data Loading & Exploration
- Loaded `student-mat.csv` using `pd.read_csv(..., sep=";")`.
- Explored dataset structure: **395 rows × 33 columns**.
- Inspected first/last rows, column names, data types, and summary statistics.
- Identified **G3** as the final grade (0–20 scale) and noted key influencing columns.

### 🔹 Task 02 — Data Cleaning
- Checked missing values across all columns (**none found**).
- Checked for duplicate rows (**none found**).
- Verified column data types.
- Inspected outliers in `absences` and `G3` using `describe()` and boxplots.
- Identified **38 students with G3 = 0** and retained them as valid real results (students who failed or did not sit the exam).
- Saved the cleaned dataset as `student_clean.csv`.

### 🔹 Task 03 — Data Visualization
Created **7 charts** using Matplotlib and Seaborn:
1. Histogram of final grade (G3)
2. Bar chart of students by gender
3. Bar chart of average G3 by study time
4. Boxplot of G3 by past failures
5. Scatter plot of G1 vs G3
6. Correlation heatmap of numerical features
7. Supporting distribution/comparison chart

Wrote **3 insights** based on the charts (e.g., strong G1–G3 correlation, impact of failures, study time relationship).

### 🔹 Task 04 — Feature Engineering & Preprocessing
- Created binary target column **`pass_fail`** (1 if G3 ≥ 10, else 0).
- Encoded categorical columns using **one-hot encoding** (`pd.get_dummies(drop_first=True)`).
- Separated features (`X`) and target (`y`).
- **Removed G3 from X** to avoid **data leakage**.
- Split data into **80% train / 20% test** using `train_test_split(random_state=42)`.
- Scaled numerical features with **StandardScaler** — fitted on training data only.
- Saved processed files:
  - `X_train_scaled.csv`, `X_test_scaled.csv`, `y_train.csv`, `y_test.csv`

---

## 📁 Repository Structure (Week 1)

```text
Week1_Data_Analysis/
├── Task01_Data_Exploration.ipynb
├── Task02_Data_Cleaning.ipynb
├── Task03_Visualization.ipynb
├── Task04_Preprocessing.ipynb
├── student_clean.csv
├── student-mat.csv
├── X_train_scaled.csv
├── X_test_scaled.csv
├── y_train.csv
├── y_test.csv
└── Screenshots/
