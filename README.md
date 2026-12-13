# Mini-Project-
# HR Analytics Dashboard – Power BI and using Excel

##  Project Overview

This project focuses on analysing employee data using Excel and Microsoft Power BI. The dashboard provides insights into workforce distribution, employee attrition, compensation, and attrition costs.

The project uses a cleaned employee dataset containing 49,975 employee records and the raw dataset is attached in this repository.


##  Project Objectives

- Analyse overall employee demographics.
- Identify employee attrition patterns.
- Understand attrition across departments and job roles.
- Examine the relationship between overtime and attrition.
- Analyse monthly income across departments and job levels.
- Evaluate the financial impact of employee attrition.
- Explore employee tenure distribution.

##  Tools & Technologies

- Microsoft Power BI
- Microsoft Excel
- Power Query
- DAX (Data Analysis Expressions)

 ##  Data Preprocessing

Before creating the Power BI dashboard, the employee dataset was cleaned and prepared to improve data quality, consistency, and accuracy.

The following data preprocessing steps were performed:

### 1. Data Inspection
- Examined the dataset structure and column names.
- Identified missing values and inconsistent records.
- Checked data types and formatting.
- Reviewed numerical and categorical columns.

### 2. Handling Missing Values
- Identified blank and NA values.
- Reviewed missing values in important columns.
- Handled missing records appropriately to maintain data quality.

### 3. Removing Duplicate Records
- Checked for duplicate employee records.
- Removed duplicate entries where identified.
- Ensured employee records were not unnecessarily repeated.

### 4. Handling Invalid Values
- Identified negative values in Monthly Income.
- Reviewed invalid numerical entries.
- Corrected data inconsistencies where appropriate.
- Checked numerical columns for unrealistic values.

### 5. Data Type Correction
- Converted numerical columns into appropriate numeric data types.
- Ensured categorical columns were formatted consistently.
- Checked date and other relevant fields.

### 6. Data Transformation
Created additional calculated columns to support dashboard analysis:

- **Attrition Flag:** Converts attrition status into numerical values (1 = Yes, 0 = No).
- **Age Group:** Groups employees into different age categories.
- **Tenure Group:** Categorises employees based on Years at Company.


##  Data Visualization

### Page 1 – Executive Overview

Provides a summary of the organisation's workforce.

**Key Performance Indicators:**
- Total Employees
- Attrition Rate
- Average Age
- Average Monthly Income
- Employees Left

**Visualizations:**
- Employee Distribution by Department
- Employees by Age Group
- Gender Distribution

**Slicers:**
- Department
- Gender
- Age Group
- Job Role

### Page 2 – Attrition Analysis

Focuses on understanding employee turnover and identifying attrition patterns.

**Key Performance Indicators:**
- Employees Left
- Attrition Rate
- Total Employees
- Total Attrition Cost

**Visualizations:**
- Attrition by Department
- Attrition by Job Role
- Overtime vs Attrition
- Attrition by Age Group

**Slicers:**
- Department
- Job Role
- Gender
- Overtime

### Page 3 – Compensation & Cost Analysis

Examines employee compensation, income distribution, and financial impact.

**Key Performance Indicators:**
- Total Attrition Cost
- Average Monthly Income
- Average Income – Employees Left
- Average Income – Employees Stayed

**Visualizations:**
- Average Income by Department
- Attrition Cost by Department
- Average Income by Job Level
- Employees by Tenure Group

**Slicers:**
- Department
- Job Level
- Gender
- Tenure Group

## 📐 DAX Measures
- These are the DAX measures implemented :

### Total Employees
```dax
Total Employees =
DISTINCTCOUNT(Data[Employee ID])
```

### Attrition Count
```dax
Attrition Count =
SUM(Data[Attrition Flag])
```

### Attrition Rate
```dax
Attrition Rate =
DIVIDE([Attrition Count], [Total Employees], 0)
```

### Average Age
```dax
Average Age =
AVERAGE(Data[Age])
```

### Average Monthly Income
```dax
Average Monthly Income =
AVERAGE(Data[Monthly income])
```

### Total Attrition Cost
```dax
Total Attrition Cost =
SUM(Data[Attrition cost])
```

##  Tenure Group Calculation

```dax
Tenure Group =
SWITCH(
    TRUE(),
    Data[Years at Company] < 2, "< 2 Years",
    Data[Years at Company] <= 5, "2–5 Years",
    "> 5 Years"
)
## Key Insights & Findings

The HR Analytics Dashboard provides the following key findings based on the employee dataset:

### 1. Workforce Overview
- The dataset contains **49,975 employee records**.
- The average monthly income is approximately **11,031.95**.
- Employee demographics can be analysed based on age, gender, department, and job role.

### 2. Employee Attrition
- A total of **8,161 employees** have left the organisation.
- **41,815 employees** are currently classified as staying.
- The overall attrition rate is approximately **16.33%**.
- Department-wise and job-role-wise analysis helps identify where employee turnover is concentrated.

### 3. Compensation Analysis
- The average monthly income is approximately **11,031.95**.
- Income comparisons across departments and job levels help understand compensation distribution.
- Comparing the average income of employees who left and those who stayed provides additional insight into workforce compensation patterns.

### 4. Financial Impact of Attrition
- The total recorded attrition cost is **203,680,000**.
- Department-wise attrition cost analysis helps identify the financial impact of employee turnover.
- Monitoring attrition costs can support workforce planning and employee retention strategies.

### 5. Employee Tenure Analysis
- Employees are grouped according to their years of service.
- Tenure analysis helps examine workforce distribution across different experience levels.
- Comparing tenure groups with attrition can help identify employee retention patterns.

### 6. Overall Conclusion

The analysis highlights the importance of monitoring employee attrition, compensation, and workforce distribution. The dashboard provides an interactive way to explore HR data and identify patterns that can support data-driven human resource management decisions.


