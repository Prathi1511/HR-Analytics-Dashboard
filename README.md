# HR Analytics Dashboard

## Project Overview

The **HR Analytics Dashboard** is an interactive Power BI dashboard designed to analyze employee data and provide insights into workforce composition and employee attrition.

The dashboard helps HR teams understand employee demographics, department-wise workforce distribution, salary-based attrition, job satisfaction, gender-based attrition, and experience-related attrition patterns.

## Dashboard Preview

![HR Analytics Dashboard](dashboard.png)

## Business Objective

The main objective of this project is to transform employee-level HR data into meaningful visual insights that can support better workforce and HR decision-making.

The dashboard focuses on:

* Understanding overall workforce composition
* Measuring employee attrition
* Identifying departments with higher attrition
* Analyzing attrition across salary slabs
* Understanding the relationship between job roles and job satisfaction
* Analyzing workforce distribution by age group
* Comparing attrition by gender
* Studying attrition across different experience levels

## Dataset

The dataset contains employee-level HR information.

* **Rows:** 1,481
* **Columns:** 37
* **File:** `HR-Analytics - 4.csv`
* **Data Type:** Employee-level HR data

Important fields include:

* Employee ID
* Age
* Age Group
* Department
* Job Role
* Gender
* Monthly Income
* Salary Slab
* Attrition
* Job Satisfaction
* Total Experience
* Years at Company

## Data Cleaning and Transformation

Data preparation was performed using **Power Query** in Power BI.

The main transformation steps included:

* Checking and removing blank records
* Identifying duplicate records
* Removing duplicate rows
* Standardizing inconsistent categorical values
* Correcting column data types
* Creating an `Attrition Count` calculated column
* Applying the transformed data to the Power BI data model

## Key Performance Indicators

| KPI                |      Value |
| ------------------ | ---------: |
| Total Employees    |     1.417K |
| Active Employees   |     1.186K |
| Attrition Count    |        231 |
| Attrition Rate     |      16.3% |
| Average Age        |      36.94 |
| Average Experience | 7.04 years |

## Dashboard Analysis

### 1. Attrition by Department

The dashboard compares employee attrition across departments.

The highest visible attrition contribution comes from:

| Department     | Attrition Count | Share |
| -------------- | --------------: | ----: |
| Administration |              84 |   36% |
| Sales          |              52 |   23% |
| Operations     |              43 |   19% |
| IT             |              30 |   13% |
| Marketing      |               9 |    4% |

This analysis helps identify departments that may require further investigation into employee retention.

### 2. Attrition by Salary Slab

The dashboard compares employees who stayed and employees who left across different salary ranges.

| Salary Slab | No Attrition | Attrition |
| ----------- | -----------: | --------: |
| 6–10 LPA    |          399 |        73 |
| 0–3 LPA     |          299 |        61 |
| 3–6 LPA     |          293 |        49 |
| 10+ LPA     |          195 |        48 |

This provides an overview of how attrition is distributed across different salary groups.

### 3. Attrition by Job Role and Job Satisfaction

The matrix visual analyzes attrition across different job roles and job satisfaction levels.

Job satisfaction is measured on a scale from **1 to 4**.

| Job Role                  |      1 |      2 |      3 |      4 |
| ------------------------- | -----: | -----: | -----: | -----: |
| Healthcare Representative |      2 |      2 |      1 |      4 |
| Human Resources           |      5 |      2 |      3 |      2 |
| Laboratory Technician     |     18 |      7 |     21 |     13 |
| Manager                   |      1 |      2 |      1 |      1 |
| Manufacturing Director    |      2 |      2 |      3 |      2 |
| Research Director         |      0 |      1 |      1 |      0 |
| Research Scientist        |     11 |     10 |     15 |      9 |
| Sales Executive           |     17 |      9 |     18 |     12 |
| Sales Representative      |      8 |     11 |      9 |      6 |
| **Total**                 | **64** | **46** | **72** | **49** |

This analysis helps identify job roles and satisfaction levels associated with employee attrition.

### 4. Age Group Distribution

The dashboard provides an overview of the workforce by age group.

| Age Group | Employee Count |
| --------- | -------------: |
| 18–25     |            117 |
| 26–35     |            588 |
| 36–45     |            446 |
| 46–55     |            222 |
| 55+       |             44 |

The **26–35** age group represents the largest employee segment in the dataset.

### 5. Attrition by Gender

The dashboard compares attrition between male and female employees.

| Gender | Attrition Count | Share |
| ------ | --------------: | ----: |
| Male   |             146 | 63.2% |
| Female |              85 | 36.8% |

This provides a demographic view of employee attrition.

### 6. Attrition Trend by Experience

The dashboard analyzes attrition across total years of experience.

The visualization covers approximately **0 to 40 years of experience**.

This analysis helps examine whether attrition patterns differ between employees at different stages of their careers.

### 7. Department-Wise Employee Count

The dashboard shows the total workforce distribution across departments.

| Department      | Employee Count |
| --------------- | -------------: |
| Operations      |            512 |
| Administration  |            406 |
| Sales           |            207 |
| IT              |            166 |
| Marketing       |             64 |
| Human Resources |             39 |
| Finance         |             23 |

Operations has the largest workforce representation, followed by Administration and Sales.

## Interactive Dashboard Features

The dashboard includes interactive slicers for:

* **Department**
* **Age Group**

These filters allow users to dynamically explore workforce and attrition information based on selected categories.

## DAX Measures

DAX was used to create calculated measures for dashboard analysis.

One of the key measures is the **Attrition Rate**, which calculates the percentage of employees who have left the organization.

The calculation uses the `DIVIDE()` function to safely handle cases where the denominator could be zero.

## Visualizations Used

The dashboard includes:

* KPI Cards
* Doughnut Chart
* Clustered Bar Chart
* Matrix
* Stacked Column Chart
* Pie Chart
* Area Chart
* Funnel Chart
* Slicers

## Tools and Technologies

* **Power BI Desktop**
* **Power Query**
* **DAX**
* **Data Cleaning and Transformation**
* **Data Visualization**
* **HR Analytics**

## Key Insights

The dashboard provides several useful workforce insights:

* The overall employee attrition rate is **16.3%**.
* Administration has the highest visible contribution to attrition at **36%**.
* The **26–35** age group represents the largest workforce segment with **588 employees**.
* Operations has the highest employee count with **512 employees**.
* Male employees account for **63.2%** of recorded attrition.
* Attrition can be analyzed across salary levels, job roles, satisfaction levels, gender, departments, and experience.
* The **6–10 LPA** salary slab has the highest number of employees in the dataset and also records 73 attrition cases.
* Interactive department and age-group slicers allow users to explore the dashboard dynamically.

## Key Learnings

Through this project, I gained practical experience in:

* Cleaning and transforming HR data using Power Query
* Creating calculated columns and DAX measures
* Designing KPI cards
* Building interactive Power BI dashboards
* Selecting appropriate visualizations for business problems
* Using slicers and filters for dynamic analysis
* Analyzing employee attrition patterns
* Extracting business insights from HR data
* Presenting analytical findings in a clear and structured format

## Project Structure

```text
HR-Analytics-Dashboard/
│
├── HR_Analytics_Dashboard.pbix
├── HR-Analytics - 4.csv
├── dashboard.png
└── README.md
```

## How to Use

1. Download or clone this repository.
2. Open `HR_Analytics_Dashboard.pbix` using **Power BI Desktop**.
3. If required, update the dataset path in Power Query to point to `HR-Analytics - 4.csv`.
4. Refresh the data.
5. Explore the dashboard using the available visualizations and slicers.
6. Use the **Department** and **Age Group** filters to perform interactive analysis.

## Project Purpose

This project demonstrates practical skills in **Power BI, Power Query, DAX, data cleaning, data visualization, and business analytics** using an HR analytics use case.

The dashboard converts raw employee data into an interactive analytical report that can help HR teams understand workforce composition and identify employee attrition patterns.
