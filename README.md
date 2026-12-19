# Student Performance Analysis

This project analyzes the `student-mat.csv` dataset (395 students, 33 columns) to understand which factors may affect a student's final grade (G3). It covers data loading, cleaning, visualization, and preprocessing for machine learning.

## Dataset

- **Source:** Student Performance dataset (`student-mat.csv`, semicolon-separated)
- **One row:** one student
- **Target:** `G3` (final grade, 0 to 20)

## Project Steps

1. **Data loading and cleaning**
   - Loaded the CSV with Pandas (`sep=";"`)
   - Checked shape, data types, missing values, and duplicates
   - Looked for unusual values in `absences` and `G3`
   - Kept students with `G3 = 0` and explained why
   - Saved the cleaned data as `student_clean.csv`

2. **Visualization**
   - Histogram of G3
   - Bar charts: students by gender, average G3 by study time
   - Boxplot: G3 by past failures
   - Scatter plot: G1 vs G3
   - Correlation heatmap
   - Three written insights

3. **Preprocessing (`Task04_Preprocessing`)**
   - Created `pass_fail` (1 if G3 >= 10, otherwise 0)
   - Converted text columns with one-hot encoding
   - Built `X` and `y`, and removed G3 from `X` to avoid data leakage
   - Split the data 80% train / 20% test (`random_state=42`)
   - Scaled features with `StandardScaler` (fit on the training set only)
   - Saved the processed data to CSV files

## Files

| File | Description |
|---|---|
| `student-mat.csv` | Original dataset |
| `student_clean.csv` | Cleaned dataset |
| `X_train.csv`, `X_test.csv` | Scaled feature sets |
| `y_train.csv`, `y_test.csv` | Target sets |
| `*.ipynb` | Notebooks showing every step |

## How to Run

1. Open the notebooks in Google Colab or Jupyter.
2. Upload the CSV files to the notebook's file area.
3. Run the cells from top to bottom.

## Libraries Used

Python, Pandas, Matplotlib, Seaborn, Scikit-learn
