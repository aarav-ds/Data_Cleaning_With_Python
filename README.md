# Customer Sales Data Cleaning & Quality Assessment

### Python | Pandas | NumPy | SciPy | Matplotlib | Seaborn

## 📌 Project Overview

This project focuses on cleaning and improving the quality of a messy customer sales dataset using Python.

The dataset contains missing values, duplicate customer records, inconsistent categorical values, invalid ages, and unusual purchase amounts.

The objective is to prepare a more reliable dataset for analysis while identifying and documenting remaining data-quality issues.

## 📊 Dataset Overview

| Metric | Value |
|---|---|
| Original Records | 10,200 |
| Original Columns | 12 |
| Final Records | 8,996 |
| Final Columns | 13 |
| Duplicate Customer IDs | 0 |
| Purchase Amount Outliers Excluded | 4 |

## 🛠️ Tools & Libraries

- Python
- Pandas
- NumPy
- SciPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## 🔍 Data Cleaning Process

### 1. Data Inspection
- Examined dataset structure and data types.
- Identified missing values and duplicate records.
- Reviewed numerical distributions.

### 2. Missing Value Handling
- Removed records without Customer IDs.
- Used median imputation for missing purchase amounts and ages.
- Used mode imputation for selected categorical fields and feedback scores.

### 3. Age Validation
- Extracted numerical ages from inconsistent text formats.
- Identified 15 invalid age values using an 18–100 validation range.
- Replaced invalid and missing ages using the median age of 43.

### 4. Standardizing Categories
- Standardized gender, city, and country values.
- Removed unnecessary spaces.
- Corrected inconsistent capitalization and known abbreviations.

### 5. Duplicate Handling
- Removed exact duplicate records.
- Retained the first occurrence of each Customer ID to create one record per customer.

### 6. Outlier Detection
- Used Z-scores to identify unusual purchase amounts.
- Applied an absolute Z-score threshold of 3.
- Excluded 4 outlier records from the final dataset.

### 7. Purchase Date Validation
- Converted date columns into datetime format.
- Identified missing purchase dates.
- Flagged purchases dated before customer signup.
- Preserved questionable dates for further investigation.

## 📈 Data Quality Findings

The final dataset contains 8,996 customer records.

| Purchase Date Status | Records |
|---|---:|
| Valid / Unflagged | 7,270 |
| Missing Purchase Date | 903 |
| Purchase Before Signup | 823 |

The analysis highlights the importance of documenting unresolved data-quality issues rather than automatically replacing or deleting questionable values.

## 📁 Project Files

- `data_cleaning.ipynb` - Python data cleaning notebook
- `cleaned_customer_sales_data.csv` - Cleaned dataset
- `messy_customer_sales_data.csv` - Original dataset
- `Customer Sales Data Quality Report.pdf` - Project report and visualizations
- `README.md` - Project documentation

## ⚠️ Limitations

- Median and mode imputation may affect the original data distribution.
- Duplicate Customer IDs were resolved using a first-occurrence rule.
- Statistically unusual purchase amounts are not necessarily incorrect.
- Purchase dates before signup require further investigation.
- Missing purchase dates were intentionally preserved.

## 🎯 Conclusion

This project demonstrates practical data cleaning, validation, and visualization skills using Python.

The final dataset contains 8,996 records with no duplicate Customer IDs, while remaining purchase-date issues are clearly identified.

The project strengthened my understanding of data preprocessing, data quality assessment, and documenting cleaning decisions.

## 📚 Acknowledgment

The foundational data cleaning workflow was developed while following a YouTube tutorial.

I extended the work by improving age validation, identifying purchase-date inconsistencies, creating additional data-quality visualizations, and documenting the cleaning decisions in a project report.

**Tutorial Reference:** https://youtu.be/ZX8vmcSTCrc

---

**Author:** Aarav Shyam Rai

**Focus:** Python | Data Cleaning | Data Quality | Data Analytics
