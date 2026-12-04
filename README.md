<img width="1163" height="568" alt="Raw_Employee_dataset pic" src="https://github.com/user-attachments/assets/147346a0-4aa3-46ea-8e3f-a860ca511648" />
<img width="1283" height="572" alt="Employee_Cleaned_Data" src="https://github.com/user-attachments/assets/278baf1d-47e4-4202-95d3-fd2b2af52950" />
<img width="1204" height="460" alt="Data_Quality_Assessment" src="https://github.com/user-attachments/assets/17b7e235-2757-42e7-9e02-617202442859" />


# HR Data Cleaning & Preparation

## 1. Project Overview

This project focuses on assessing, cleaning, transforming, and validating a messy HR employee dataset using Microsoft Excel and Power Query.

The dataset contains employee information with several data quality issues, including missing values, invalid salary entries, inconsistent formatting, negative phone number values, and a combined department and region column.

The goal of this project was to improve the structure, consistency, and reliability of the dataset by identifying data quality issues, applying appropriate cleaning techniques, and preparing the data for future HR analysis and reporting.

## 2. Project Objectives

The main objectives of this project were to:

- Inspect and understand the structure of the raw employee dataset.
- Identify missing values, duplicate records, inconsistent formats, and invalid entries.
- Assess the extent of the identified data quality issues.
- Clean and standardise employee information.
- Split combined columns into separate, meaningful fields.
- Apply appropriate data types to the dataset columns.
- Validate the cleaned dataset to assess the effectiveness of the cleaning process.
- Compare the data quality of the original and cleaned datasets.

## 3. Dataset Overview

The dataset used for this project is the **Messy Employee Dataset**, obtained from Kaggle. It is a synthetic HR dataset containing employee-related information.

**Dataset source:** [Messy Employee Dataset – Kaggle](https://www.kaggle.com/datasets/desolution01/messy-employee-dataset)

### Dataset Information

| Description | Details |
|---|---|
| Dataset Name | Messy Employee Dataset |
| Dataset Type | Synthetic HR Employee Data |
| Original Records | 1,020 |
| Original Columns | 12 |
| Final Columns | 13 |
| Data Source | Kaggle |
| Tools Used | Microsoft Excel and Power Query |

### Original Dataset Columns

The original dataset contained the following 12 columns:

1. Employee_ID
2. First_Name
3. Last_Name
4. Age
5. Department_Region
6. Status
7. Join_Date
8. Salary
9. Email
10. Phone
11. Performance_Score
12. Remote_Work

During the cleaning process, the `Department_Region` column was split into two separate columns: `Department` and `Region`.

This resulted in a final dataset containing 13 columns.

## 4. Tools and Technologies

### Microsoft Excel
Used for initial data inspection, data quality assessment, and validation.

Key skills applied:
- Data inspection and profiling.
- Identifying missing values.
- Identifying duplicate records.
- Using COUNTIF and COUNTBLANK functions.
- Investigating invalid and inconsistent entries.
- Documenting data quality findings.
- Performing validation checks.

### Power Query
Used for cleaning, standardising, and transforming the employee dataset.

Key skills applied:
- Handling missing and invalid values.
- Replacing invalid entries with null values.
- Splitting columns.
- Standardising text values.
- Transforming data types.
- Cleaning phone number values.
- Preparing structured data for analysis.

## 5. Data Quality Assessment

An initial data quality assessment was performed using Microsoft Excel to identify issues in the original dataset before cleaning.

The assessment covered missing values, duplicate records, inconsistent formats, invalid entries, and the general structure of the dataset.

### Data Quality Findings

| Column | Identified Issue / Observation | Affected Records |
|---|---|---:|
| Employee_ID | No missing or duplicate IDs identified | 0 |
| First_Name | No missing values identified | 0 |
| Last_Name | No missing values identified | 0 |
| Age | Missing values identified | 211 |
| Department_Region | Department and region combined in one column | 1,020 |
| Status | Contains Active, Inactive, and Pending categories | Reviewed |
| Join_Date | Date values required consistency checks | Reviewed |
| Salary | Invalid `N/A` text entries identified | 24 |
| Email | No missing values or duplicate email entries identified | 0 |
| Phone | Negative phone number values identified | 1,020 |
| Performance_Score | Contains different performance rating categories | Reviewed |
| Remote_Work | Contains Boolean values (TRUE/FALSE) | Reviewed |

### Key Findings

- **Missing Age values:** 211 records contained missing Age values.
- **Invalid Salary entries:** 24 records contained `N/A` instead of numerical salary values.
- **Combined Department and Region:** All 1,020 records contained department and region information in one column.
- **Phone number values:** All 1,020 phone entries were identified with negative signs.
- **Employee identifiers:** No missing or duplicate Employee_ID values were identified.
- **Duplicate records:** No exact duplicate rows were identified during the assessment.
- **Text and date consistency:** Relevant text fields and date values were reviewed for standardisation.

The findings and proposed cleaning actions were documented in the Data Quality Assessment worksheet.

## 6. Project Files & Data Preview

This section presents the key datasets and working files used and produced during the data cleaning process.

### 6.1 Raw Employee Dataset

The original employee dataset obtained from Kaggle before cleaning or transformation.

![Raw Employee Dataset](<img width="1163" height="568" alt="Raw_Employee_dataset pic" src="https://github.com/user-attachments/assets/147346a0-4aa3-46ea-8e3f-a860ca511648" />)

### 6.2 Data Quality Assessment

The Excel worksheet documenting the identified data quality issues, affected records, proposed actions, and cleaning decisions.

![Data Quality Assessment](<img width="1204" height="460" alt="Data_Quality_Assessment" src="https://github.com/user-attachments/assets/17b7e235-2757-42e7-9e02-617202442859" />)

### 6.3 Cleaned Employee Dataset

The structured and standardised employee dataset produced after cleaning and transformation using Power Query.

![Cleaned Employee Dataset](<img width="1283" height="572" alt="Employee_Cleaned_Data" src="https://github.com/user-attachments/assets/278baf1d-47e4-4202-95d3-fd2b2af52950" />)

*Note: The images above are preview placeholders. Replace the paths with the actual image filenames and folders uploaded to this repository.*

## 7. Data Cleaning and Transformation

The cleaning and transformation process was carried out using Microsoft Excel and Power Query.

The following actions were performed:

### 7.1 Handling Missing Age Values

A total of 211 missing values were identified in the Age column.

These values were retained as blanks because the actual ages could not be determined from the available dataset. No assumptions or unsupported values were introduced.

### 7.2 Cleaning Salary Values

The Salary column contained 24 entries recorded as `N/A`.

These invalid text entries were converted to null values to ensure that the column contained numerical salary values where available.

The affected employee records were retained rather than deleted.

### 7.3 Splitting Department and Region

The original `Department_Region` column contained two pieces of information in one field.

Power Query was used to split the column into two separate columns:

- Department
- Region

This improved the structure of the dataset and made the information easier to filter, group, and analyse independently.

### 7.4 Standardising Employee Names and Email Addresses

Text standardisation was applied to relevant fields.

- Employee names were cleaned and standardised using consistent capitalisation.
- Email addresses were converted to lowercase.
- Relevant text values were reviewed for unnecessary spaces and inconsistencies.

### 7.5 Standardising Phone Numbers

The phone number values originally contained negative signs.

The negative signs were removed as part of the standardisation process, and the Phone column was treated as text to preserve phone number formatting and prevent unwanted numerical calculations.

### 7.6 Standardising Join_Date

The Join_Date column was reviewed and standardised to provide a consistent date representation.

The column was assigned an appropriate date data type to support date-related operations and future analysis.

### 7.7 Correcting Data Types

Appropriate data types were assigned to the relevant columns.

| Column | Data Type |
|---|---|
| Employee_ID | Text |
| First_Name | Text |
| Last_Name | Text |
| Age | Whole Number |
| Department | Text |
| Region | Text |
| Status | Text |
| Join_Date | Date |
| Salary | Decimal Number |
| Email | Text |
| Phone | Text |
| Performance_Score | Text |
| Remote_Work | Boolean |

## 8. Data Validation and Quality Control

After the cleaning and transformation process, validation checks were performed to assess the quality and consistency of the resulting dataset.

The validation process focused on the following areas:

- **Employee ID validation:** Checking for missing and duplicate Employee_ID values.
- **Missing values validation:** Confirming that the 211 missing Age values were retained as blanks and that the 24 invalid Salary entries were converted to null values.
- **Duplicate validation:** Checking for exact duplicate rows and duplicate Employee_ID values.
- **Department and Region validation:** Confirming that the combined column was successfully split into two separate fields.
- **Salary validation:** Checking that the available salary values were numerical and that invalid `N/A` entries no longer remained.
- **Phone number validation:** Checking that the unwanted negative signs were removed and that phone values were stored as text.
- **Date validation:** Checking that Join_Date values were recognised as dates and consistently represented.
- **Text standardisation validation:** Reviewing names, email addresses, and categorical fields for formatting inconsistencies.
- **Data type validation:** Confirming that the columns had appropriate data types.
- **Record count validation:** Comparing the original and cleaned datasets to ensure that the expected employee records were retained.

These checks were intended to confirm that the cleaning activities improved the dataset without introducing unintended changes.

## 9. Before-and-After Data Quality Summary

A before-and-after comparison was prepared to demonstrate the changes made during the cleaning process.

The summary compares the original dataset with the cleaned dataset across key data quality indicators.

| Data Quality Metric | Before Cleaning | After Cleaning |
|---|---:|---:|
| Total Records | 1,020 | 1,020 |
| Total Columns | 12 | 13 |
| Missing Age Values | 211 | 211 |
| Invalid Salary N/A Entries | 24 | 0 |
| Exact Duplicate Rows | 0 | 0 |
| Duplicate Employee_IDs | 0 | 0 |
| Combined Department_Region Column | 1 | 0 |
| Separate Department and Region Columns | 0 | 2 |
| Negative Phone Values | 1,020 | 0 |

*The after-cleaning figures should be confirmed against the completed validation checks before publication. The missing Age values were intentionally retained, while the Salary N/A entries were converted to null values.*

## 10. Project Outcomes and Business Relevance

The project improved the structure, consistency, and usability of the original employee dataset.

### Key Outcomes

- Improved the structure of the employee dataset from 12 to 13 columns.
- Separated Department and Region into independent fields.
- Converted invalid Salary text entries into null values.
- Retained missing Age values transparently rather than introducing unsupported estimates.
- Standardised employee names and email capitalisation.
- Standardised phone number values and stored them as text.
- Improved consistency of date values and column data types.
- Applied validation checks to assess the quality of the cleaned dataset.

### Business Relevance

A well-prepared employee dataset can support future HR activities and analysis, including:

- Workforce distribution by department and region.
- Employee age and demographic analysis, subject to missing data limitations.
- Salary and compensation analysis using available salary values.
- Employee status reporting.
- Performance rating analysis.
- Remote work analysis.
- Employee record management and reporting.

Improving the quality of the underlying data is an important step towards reliable HR reporting and data-driven decision-making.

## 11. Project Deliverables

The project consists of the following four deliverables:

1. **Raw Employee Dataset:** The original Kaggle dataset preserved without modification.
2. **Data Quality Assessment:** An Excel worksheet documenting identified data quality issues, affected records, proposed actions, and actions taken.
3. **Cleaned Employee Dataset:** The structured and standardised employee dataset produced through Power Query.
4. **Before-and-After Data Quality Summary:** An Excel summary comparing the data quality of the original dataset with the cleaned dataset.

## 12. Conclusion

This project provided practical experience in assessing, cleaning, transforming, and validating a messy HR employee dataset.

Using Microsoft Excel and Power Query, I identified data quality issues, applied appropriate cleaning techniques, standardised employee information, and improved the overall structure of the dataset.

The project also reinforced the importance of making evidence-based cleaning decisions, handling missing information transparently, documenting transformation steps, and validating data after cleaning.

The final cleaned dataset provides a more structured foundation for future HR analysis and reporting.

Overall, this project demonstrates my practical ability to work with imperfect datasets, identify data quality problems, apply suitable cleaning techniques, and prepare data for reliable analysis.
