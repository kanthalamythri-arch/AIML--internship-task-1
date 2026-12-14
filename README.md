# AI & ML Internship – Task 1

## Data Cleaning and Preprocessing

### Objective
To clean and prepare the Titanic dataset for Machine Learning using Python.

### Tools Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

### Dataset
Titanic Dataset from Kaggle.

### Steps Performed
1. Loaded and explored the dataset.
2. Checked missing values.
3. Filled missing Age values using Median.
4. Filled missing Embarked values using Mode.
5. Removed the Cabin column due to excessive missing values.
6. Applied Label Encoding to Sex.
7. Applied One-Hot Encoding to Embarked.
8. Standardized Age and Fare using StandardScaler.
9. Detected outliers using Boxplots and IQR.
10. Filtered outliers into a separate dataset.

### Final Dataset
- Original rows: 891
- Rows after outlier filtering: 718
- Columns: 13

### Output
`titanic_cleaned.csv`

### Conclusion
Successfully performed data cleaning and preprocessing using Python libraries.
