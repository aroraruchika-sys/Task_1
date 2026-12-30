# Data Cleaning Notes

## 1. Project Overview
This project focuses on cleaning retail transaction records using Python and Pandas. The objective is to improve data quality by identifying and handling duplicate records, missing values and invalid dates.

## 2. Data Inspection
- Loaded the original CSV dataset using Pandas.
- Inspected rows, columns and data types.
- Checked missing values and duplicate records.
- Examined Order IDs, dates and unit prices.

## 3. Data Cleaning Steps

### Duplicate Removal
- Identified exact duplicate records.
- keeping the first occurrence.
- Removed repeated copies.

### Missing Values
- Identified missing values in important columns.
- Quarantined records with missing unit prices.
- removed null values.

### Date Cleaning
- Converted date values into the appropriate date format.
- Identified invalid dates.
- Quarantined records containing invalid dates.

### Category Standardization
- Removed unnecessary spaces.
- Standardized category formatting using Pandas string functions.

### Returned Transactions
- Excluded returned transactions from transaction amount calculations.

## 4. Transaction Calculation
Calculated transaction amounts using:

Transaction Amount = Quantity × Unit Price

Calculations were performed only on valid, non-returned transactions.

## 5. Validation Testing
Performed three validation tests:
- Normal input.
- Missing or empty input.
- Constraint violation.

## 6. Output Files
- cleaned_sales.csv
- quarantined_records.csv
- quality_log.xlsx
- validation_results.csv

## 7. Conclusion
The cleaning process helped identify data-quality issues, remove exact duplicates, handle invalid records and prepare a clean dataset for further analysis.