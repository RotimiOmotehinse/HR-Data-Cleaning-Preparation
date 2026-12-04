# HR-Data-Cleaning-Preparation

## 1. Project Overview

This project focuses on assessing, cleaning, and preparing a messy employee dataset for reliable HR analysis and reporting.

The dataset contains employee information with several data quality issues, including missing values, invalid salary entries, inconsistent formatting, negative phone number values, and a combined department and region column.

Using Microsoft Excel and Power Query, I carried out an initial data quality assessment, applied appropriate cleaning and transformation steps, and performed validation checks to improve the structure, consistency, and reliability of the dataset.

The objective was to transform the original raw employee dataset into a cleaner, more structured dataset that can serve as a reliable foundation for future HR analysis and reporting.

## 2. Project Objectives

The main objectives of this project were to:

- Examine the raw employee dataset and understand its structure.
- Identify missing values, duplicate records, inconsistent formats, and invalid entries.
- Assess the extent of the identified data quality issues.
- Clean and standardise employee information.
- Split combined columns into separate, meaningful fields.
- Apply appropriate data types to the dataset columns.
- Validate the cleaned dataset to assess the effectiveness of the cleaning process.
- Document the cleaning decisions, transformations, and validation activities.

## 3. Dataset Overview

The dataset used for this project was the **Messy Employee Dataset**, obtained from Kaggle. It is a synthetic HR dataset containing employee-related information.

The original dataset consisted of 1,020 records and 12 columns.

### Original Dataset Columns

| Column Name | Description |
|---|---|
| Employee_ID | Unique identifier assigned to each employee |
| First_Name | Employee's first name |
| Last_Name | Employee's last name |
| Age | Employee's age |
| Department_Region | Combined department and region information |
| Status | Employee status |
| Join_Date | Employee's joining date |
| Salary | Employee salary information |
| Email | Employee email address |
| Phone | Employee phone number |
| Performance_Score | Employee performance rating |
| Remote_Work | Indicates whether an employee works remotely |

During the cleaning process, the `Department_Region` column was split into two separate columns: `Department` and `Region`.

As a result, the cleaned dataset contains **13 columns**.

## 4. Data Quality Assessment

An initial assessment was conducted using Microsoft Excel to identify and investigate data quality issues in the original dataset.

The assessment covered missing values, duplicate records, inconsistent formats, invalid entries, and the general structure of the dataset.

The following issues and observations were identified:

| Column | Data Quality Issue / Observation | Affected Records |
|---|---|---:|
| Employee_ID | No missing or duplicate employee IDs identified | 0 |
| First_Name | No missing values identified | 0 |
| Last_Name | No missing values identified | 0 |
| Age | Missing values identified | 211 |
| Department_Region | Department and region information combined in one column | 1,020 |
| Status | Contains employee status categories such as Active, Inactive, and Pending | Reviewed |
| Join_Date | Date values required consistency checks and standardisation | Reviewed |
| Salary | Invalid `N/A` text entries identified | 24 |
| Email | No missing values or duplicate email entries identified | 0 |
| Phone | Negative phone number values identified | 1,020 |
| Performance_Score | Contains performance rating categories requiring consistency checks | Reviewed |
| Remote_Work | Contains Boolean values (TRUE/FALSE) | Reviewed |

### Key Assessment Findings

- **Missing Age values:** 211 records had missing Age values.
- **Invalid Salary entries:** 24 records contained `N/A` instead of numerical salary values.
- **Combined column:** All 1,020 records contained department and region information in a single column.
- **Phone number values:** All 1,020 phone entries were identified with negative signs and required standardisation.
- **Employee identifiers:** No missing or duplicate Employee_ID values were identified.
- **Duplicate records:** No exact duplicate rows were identified during the assessment.
- **Text and date consistency:** Relevant text fields and date values were reviewed for standardisation.

The findings were documented in the Data Quality Assessment worksheet, together with the proposed cleaning actions.

## 5. Data Cleaning and Transformation

The cleaning and transformation process was carried out using Microsoft Excel and Power Query.

The following actions were performed:

### 5.1 Handling Missing Age Values

A total of 211 missing values were identified in the Age column.

These values were retained as blanks because the actual ages could not be determined from the available dataset. No assumptions or invented values were introduced.

### 5.2 Cleaning Salary Values

The Salary column contained 24 entries recorded as `N/A`.

These invalid text entries were converted to null values to ensure that the column contained numerical salary values where available.

The affected employee records were retained rather than deleted.

### 5.3 Splitting Department and Region

The original `Department_Region` column contained two pieces of information in one field.

Power Query was used to split the column into two separate columns:

- Department
- Region

This improved the structure of the dataset and made the information easier to filter, group, and analyse independently.

### 5.4 Standardising Employee Names and Email Addresses

Text standardisation was applied to the relevant fields.

- Employee names were cleaned and standardised using consistent capitalisation.
- Email addresses were converted to lowercase.
- Relevant text values were reviewed for unnecessary spaces and inconsistencies.

### 5.5 Standardising Phone Numbers

The phone number values originally contained negative signs.

The negative signs were removed as part of the standardisation process, and the Phone column was treated as text to preserve phone number formatting and prevent unwanted numerical calculations.

### 5.6 Standardising Join_Date

The Join_Date column was reviewed and standardised to provide a consistent date representation.

The column was assigned an appropriate date data type to support date-related operations and future analysis.

### 5.7 Correcting Data Types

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
| Salary | Number |
| Email | Text |
| Phone | Text |
| Performance_Score | Text |
| Remote_Work | Boolean |

This helped improve consistency and ensured that the columns were structured appropriately for their intended use.

## 6. Data Validation and Quality Control

After the cleaning and transformation process, validation checks were performed to assess the quality and consistency of the resulting dataset.

The validation process focused on confirming that the cleaning actions had been applied correctly and that the dataset retained its expected structure.

The following checks were considered:

- Confirming that the cleaned dataset retained all 1,020 employee records.
- Checking that Employee_ID values remained complete and unique.
- Rechecking the Age column to confirm that the 211 missing values were retained as blanks.
- Checking that the 24 invalid `N/A` Salary entries had been converted to null values.
- Confirming that the Department and Region columns were successfully separated.
- Checking that negative signs were no longer present in the standardised Phone values.
- Reviewing the consistency of employee names, email addresses, and categorical fields.
- Confirming that the relevant columns had appropriate data types.
- Checking for duplicate records after the cleaning process.

The validation process helped establish whether the dataset had been cleaned and structured according to the decisions documented during the assessment.

## 7. Tools and Skills Applied

### Microsoft Excel

Excel was used for the initial inspection, data quality assessment, and validation activities.

Key skills applied included:

- Data inspection and profiling.
- Identifying missing values.
- Identifying duplicate records.
- Using COUNTIF and COUNTBLANK for data quality checks.
- Investigating invalid and inconsistent entries.
- Documenting data quality findings.
- Performing validation checks.

### Power Query

Power Query was used for the data cleaning and transformation process.

Key skills applied included:

- Removing and replacing invalid values.
- Handling null values.
- Splitting columns.
- Standardising text values.
- Transforming data types.
- Cleaning and standardising phone number values.
- Preparing a structured dataset for further analysis.

## 8. Project Outcomes and Business Relevance

The project improved the structure, consistency, and usability of the original employee dataset.

The major outcomes included:

- A more structured employee dataset with 13 columns.
- Separate Department and Region fields for easier categorisation.
- Invalid Salary text entries converted to null values.
- Missing Age values retained transparently rather than replaced with unsupported estimates.
- Standardised employee names and email capitalisation.
- Standardised phone number values stored as text.
- Improved consistency of date values and column data types.
- Validation checks to assess the quality of the cleaned dataset.

### Business Relevance

A well-prepared employee dataset can support future HR activities and analysis, including:

- Workforce distribution by department and region.
- Employee age and demographic analysis, subject to missing data limitations.
- Salary and compensation analysis using available salary values.
- Employee status reporting.
- Performance rating analysis.
- Remote work analysis.
- Employee record management and reporting.

By improving the quality of the underlying data, this project demonstrates the importance of data cleaning and preparation before carrying out meaningful analysis or making data-driven decisions.

## 9. Final Project Deliverables

The project consists of the following four deliverables:

1. **Raw Employee Dataset:** The original Kaggle dataset preserved without modification.
2. **Data Quality Assessment:** An Excel worksheet documenting identified data quality issues, affected records, proposed actions, and actions taken.
3. **Cleaned Employee Dataset:** The structured and standardised employee dataset produced through Power Query.
4. **Before-and-After Data Quality Summary:** An Excel summary comparing the data quality of the original dataset with the cleaned dataset.

## 10. Conclusion

This project provided practical experience in assessing, cleaning, transforming, and validating a real-world-style HR dataset.

Using Microsoft Excel and Power Query, I identified data quality issues, applied appropriate cleaning techniques, standardised employee information, and improved the overall structure of the dataset.

The project also reinforced the importance of making evidence-based cleaning decisions, retaining records where appropriate, handling missing information transparently, and validating data after transformation.

The final cleaned dataset provides a more structured foundation for future HR analysis and reporting.

Overall, this project demonstrates my practical ability to work with imperfect datasets, identify data quality problems, apply suitable cleaning techniques, and prepare data for reliable analysis.
