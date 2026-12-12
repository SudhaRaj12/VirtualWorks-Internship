# Healthcare Data Cleaning & Understanding

## 1. Project Overview
This project focuses on cleaning and analysing a synthetic healthcare admissions dataset using Google Sheets. The goal is to understand patient demographics, common diseases, medicines, and data quality issues.

**Dataset:** Synthetic healthcare admissions data  
**Original Records:** 2,002  
**Tools:** Google Sheets, Pivot Tables, Spreadsheet Formulas

## 2. Dataset Columns

The dataset contains 12 columns:

| Column | Data Type |
|---|---|
| patient_id | Identifier |
| age | Numeric |
| gender | Categorical |
| admission_date | Date |
| discharge_date | Date |
| department | Categorical |
| diagnosis | Categorical |
| medicine | Categorical |
| dose_mg | Numeric |
| length_of_stay_days | Numeric |
| payer | Categorical |
| outcome | Categorical |

## 3. Data Cleaning

The following activities were performed:

- Removed 42 duplicate records.
- Standardized labels in Gender, Diagnosis, Department, and Medicine columns.
- Identified missing values.
- Flagged invalid ages and negative medicine doses.
- Formatted admission and discharge dates.
- Identified date and length-of-stay inconsistencies.

## 4. Data Analysis

### Top 5 Diagnoses

| Diagnosis | Count |
|---|---:|
Diabetes |	268
Hypertension |	250
Gastroenteritis |	164
Fracture |	162
Pneumonia |	146

### Top 5 Medicines

| Medicine | Count |
|---|---:|
Paracetamol |	209
Amlodipine |	132
Telmisartan |	118
Azithromycin |	111
Ceftriaxone |	103

### Average Age Analysis

| Category | Average Age |
|---|---:|
| Overall | 42.11 years |
| Female | 42.36 years |
| Male | 41.88 years |

*Average age calculations exclude missing and out-of-range ages.*

## 5. Data Quality Issues

- Missing values in Age, Department, and Payer.
- One negative age and four unusually high ages.
- Five negative medicine dosage values.
- Four records with discharge dates earlier than admission dates.
- Four length-of-stay inconsistencies.

Invalid values were flagged for review rather than changed without supporting information.

## 6. Project Summary

Analysed a synthetic healthcare admissions dataset containing 2,002 records. Removed duplicate records and standardized inconsistent category labels. Identified missing values and flagged invalid data. Found the five most common diagnoses and medicines using Pivot Tables. Calculated average age overall and by gender. The project helped improve my practical skills in data cleaning, data analysis, and Google Sheets.

## 7. Tools and Skills Used

- Google Sheets
- Data Cleaning
- Data Validation
- Pivot Tables
- AVERAGE and AVERAGEIFS
- COUNTIF and COUNTIFS
- Data Analysis
- Data Interpretation

## 8. Learning Outcomes

- Learned how to identify and remove duplicate records.
- Practised handling missing and invalid values.
- Standardized inconsistent categorical data.
- Analysed diagnoses and medicines using Pivot Tables.
- Calculated average age overall and by gender.
- Improved data interpretation and reporting skills.

## 10. Disclaimer

This project uses synthetic data for educational and portfolio purposes only. It does not contain real patient records and must not be used for medical decision-making.
