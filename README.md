# Mini-Project-
# HR Analytics Dashboard – Power BI and using Excel

## 📌 Project Overview

This project focuses on analysing employee data using Microsoft Power BI. The dashboard provides insights into workforce distribution, employee attrition, compensation, and attrition costs.

The project uses a cleaned employee dataset containing 49,975 employee records.

## 🎯 Project Objectives

- Analyse overall employee demographics.
- Identify employee attrition patterns.
- Understand attrition across departments and job roles.
- Examine the relationship between overtime and attrition.
- Analyse monthly income across departments and job levels.
- Evaluate the financial impact of employee attrition.
- Explore employee tenure distribution.

## 🛠️ Tools & Technologies

- Microsoft Power BI
- Microsoft Excel
- Power Query
- DAX (Data Analysis Expressions)

## 📊 Data Visualization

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

## 📅 Tenure Group Calculation

```dax
Tenure Group =
SWITCH(
    TRUE(),
    Data[Years at Company] < 2, "< 2 Years",
    Data[Years at Company] <= 5, "2–5 Years",
    "> 5 Years"
)
`
