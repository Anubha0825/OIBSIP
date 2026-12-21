# Oasis Infobyte SIP — Data Analytics
## Level 1 · Task 3: Cleaning Data

### Objective
Clean a raw dataset in Python (Google Colab), document every cleaning decision, verify zero missing values, and export an analysis-ready CSV.

### Dataset
* **Source:** Kaggle Titanic dataset (`train.csv`, used as `messy_data.csv`)
* **Cleaned Output:** `cleaned_data.csv`
* **Notebook:** `cleaning_data.ipynb`

### Cleaning Steps & Decisions
1. **Inspection & Quality Report:** Audited shape `(891, 12)`, column dtypes, unique values, and missing counts.
2. **Duplicate Check:** Confirmed `0` duplicate rows (`drop_duplicates()`).
3. **Missing Values:** Dropped `Cabin` (77.10% missing, 687 nulls); imputed `Age` (177 nulls) with the median and `Embarked` (2 nulls) with the mode.
4. **Standardization & Types:** Trimmed whitespace on text columns, standardized `Sex` values, and cast `PassengerId` to string.
5. **Outlier Handling (IQR):** Detected and capped outliers using `1.5 * IQR` (`Age`: 66, `SibSp`: 46, `Parch`: 213, `Fare`: 116) to retain rows without extreme skew.
6. **Verification:** Confirmed `0` standard `NaN` cells and `0` disguised missing strings (`NA`, `N/A`, `null`, blank).

### Before vs. After Summary

| Metric | Before Cleaning | After Cleaning | Change |
| :--- | :---: | :---: | :---: |
| Row Count | 891 | 891 | 0 |
| Column Count | 12 | 11 | -1 |
| Total Missing (Null) Cells | 866 | 0 | -866 |
| Duplicate Rows | 0 | 0 | 0 |
| Object/String Columns | 5 | 4 | -1 |
