# Customer_Shopping_Behaviour
# 🛍️ Customer Shopping Behavior Analysis

## 📌 Overview

This project focuses on analyzing customer shopping behavior to understand purchasing patterns, customer preferences, and shopping trends.

The project follows an end-to-end data analytics workflow, starting with loading raw data using Python, performing Exploratory Data Analysis (EDA), cleaning and transforming data, running SQL queries in PostgreSQL, and building an interactive Power BI dashboard.

A project presentation was also created using Gamma to communicate the analysis and findings effectively.

## 📂 Dataset

- **Dataset Name:** Customer Shopping Behavior
- **Records:** 3,900
- **Columns:** 18
- **Format:** CSV

The dataset contains customer information, including:

- Customer ID and Age
- Gender and Location
- Items Purchased and Categories
- Purchase Amount
- Review Ratings
- Subscription Status
- Shipping Type
- Payment Method
- Purchase Frequency
- Discounts and Previous Purchases

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| Python | Data analysis and manipulation |
| Pandas | Data cleaning and transformation |
| NumPy | Numerical operations |
| Jupyter Notebook | Writing and executing Python code |
| PostgreSQL | Database management |
| SQL | Querying and analyzing customer data |
| Power BI | Interactive dashboard development |
| Gamma AI | Project presentation |

## ⚙️ Project Workflow

### 1. Data Loading
- Imported the dataset using Pandas.
- Examined the dataset structure and dimensions.
- Reviewed column names and data types.

### 2. Exploratory Data Analysis (EDA)
- Analyzed numerical and categorical variables.
- Used descriptive statistics to understand the dataset.
- Identified missing values and potential data quality issues.
- Explored customer demographics and purchasing behavior.

### 3. Data Cleaning & Transformation
- Identified and handled missing values in Review Rating.
- Replaced missing ratings using category-wise median values.
- Removed duplicate columns and unnecessary whitespace.
- Standardized column names.
- Created age groups using customer age.
- Converted purchase frequency into numerical day values.
- Removed redundant columns.

### 4. SQL Analysis
- Connected Python with PostgreSQL.
- Loaded the cleaned dataset into a PostgreSQL database.
- Created and queried the customer table.
- Used SQL queries to analyze customer purchasing patterns and behavior.

### 5. Dashboard Development
- Developed an interactive dashboard using Power BI.
- Presented key customer and shopping behavior metrics.
- Used visualizations to make the analysis easier to understand.

### 6. Project Presentation
- Created a professional project presentation using Gamma AI.
- Summarized the project workflow, analysis, dashboard, and key findings.

## 📊 Dashboard

The Power BI dashboard provides a visual overview of customer shopping behavior and purchasing patterns.

**Dashboard File:** `Customer_Behaviour_Dashboard.pbix`

Open the `.pbix` file using Microsoft Power BI Desktop to explore the dashboard.

## 📈 Results & Outcomes

- Successfully analyzed 3,900 customer records.
- Identified and handled missing values using category-based median imputation.
- Improved data consistency through column standardization and duplicate-column removal.
- Created additional analytical features, including age groups and purchase frequency in days.
- Integrated Python with PostgreSQL for structured data storage.
- Used SQL for customer behavior analysis.
- Developed an interactive Power BI dashboard.
- Created a presentation to communicate the project findings.

