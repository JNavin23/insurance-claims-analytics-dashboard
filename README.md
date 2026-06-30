# Insurance Claims Analytics Dashboard

## Project Overview

This project demonstrates an end-to-end Business Intelligence solution built using Power BI. The dashboard analyzes insurance claim data to provide insights into claim performance, customer risk, policy distribution, and operational efficiency.

The project follows a complete BI workflow including data cleaning, transformation, data modeling, DAX calculations, and interactive dashboard development.

---

## Tools Used

- Power BI
- Power Query
- DAX
- Microsoft Excel

---

## Dataset

- 5,000+ Insurance Claim Records
- Raw operational dataset
- Intentionally cleaned using Power Query
- Star Schema data model

---

## Project Workflow

### 1. Data Cleaning (Power Query)

Performed multiple ETL operations including:

- Removed unnecessary columns
- Corrected data types
- Fixed date formats using Locale
- Removed duplicate records
- Removed invalid claim amounts
- Standardized categorical values
- Trimmed and cleaned text fields
- Handled missing values

---

### 2. Data Modeling

Implemented a Star Schema consisting of:

- Fact_Claims
- Dim_Customer
- Dim_Policy
- Dim_State
- Dim_Agent
- Dim_Hospital
- Date Table

---

### 3. DAX Measures

Developed multiple business measures including:

- Total Claims
- Total Claim Amount
- Approved Claim Amount
- Approval Rate %
- Average Claim Amount
- Average Processing Days
- Distinct Customers
- Fraud Rate %
- Pending Claims
- High Value Claims

Advanced DAX functions used:

- CALCULATE()
- FILTER()
- DIVIDE()
- IF()
- SWITCH()
- SUMX()
- RANKX()
- SELECTEDVALUE()
- ALL()
- ALLEXCEPT()
- REMOVEFILTERS()
- KEEPFILTERS()

---

## Dashboard Pages

### Executive Claims Overview

Features:

- KPI Cards
- Monthly Claim Trend
- Claim Amount by Policy Type
- Dynamic Report Title
- Interactive Slicers

Screenshot:

![Executive Dashboard](Executive_Claims_Overview.png)

---

### Customer Risk & Insights

Features:

- Distinct Customer KPI
- Fraud Rate
- Average Processing Days
- Top States Analysis
- Claim Status Distribution

Screenshot:

![Customer Dashboard](Customer_Risk_Insights.png)

---

## Business Insights

The dashboard helps answer business questions such as:

- Which policy type generates the highest claim amount?
- Which states have the highest insurance claims?
- What is the overall approval rate?
- How efficiently are claims processed?
- What percentage of claims are marked as fraud?
- How many high-value claims exist?

---

## Skills Demonstrated

- Data Cleaning
- ETL using Power Query
- Star Schema Modeling
- DAX
- Interactive Dashboard Design
- KPI Development
- Business Intelligence Reporting

---

## Author

Navin
