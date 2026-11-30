# telecom-customer-churn-analysis
## 1. Introduction

Customer churn is a major challenge for telecommunications companies. When customers discontinue their subscriptions, businesses lose revenue and may incur additional costs trying to acquire new customers.

This project analyses customer churn in a telecommunications company to understand customer behaviour, identify factors associated with churn, and provide recommendations that could help improve customer retention.

The project uses MySQL for data cleaning and exploratory data analysis, and Microsoft Excel for descriptive statistics, data visualisation and dashboard development.

## 2. Project Objectives

The objectives of this project are to:

- Examine the overall customer churn rate.
- Identify demographic factors associated with customer churn.
- Analyse the relationship between customer account information and churn.
- Examine how subscribed services relate to customer churn.
- Compare the average monthly charges of customers who churned and those who remained.
- Present key findings through an Excel dashboard.
- Provide recommendations that could help improve customer retention.

## 3. Dataset Source

The dataset used for this project is the [Telco Customer Churn Dataset](https://www.kaggle.com/datasets/blastchar/telco-customer-churn), obtained from Kaggle.

The dataset contains 7,043 customer records and 21 columns. It includes customer demographics, account information, subscribed services, billing information and churn status.
Tool Excel: https://docs.google.com/spreadsheets/d/1Y2ZIgnX2pr96VEXzPgwOMiz9Gas1XBDC/edit?usp=sharing&ouid=108877314683277904918&rtpof=true&sd=true

## 4. Tools Used

- **MySQL:** Database creation, data cleaning, data transformation and exploratory data analysis.
- **Microsoft Excel:** Descriptive statistics, PivotTables, PivotCharts and dashboard development.
- **GitHub:** Project documentation and sharing of the project files.

## 5. Data Cleaning (MySQL)

Data cleaning was carried out in MySQL to prepare the dataset for analysis. A raw table was created and a separate cleaned table was used for the cleaning and transformation process.

### 5.1 Database and Table Creation

A database named `telco_churn` was created, followed by a raw table named `telco_churn_raw`. Appropriate data types were assigned to the columns.
![Uploading image.png…]()


The `Total_Charges` column was initially stored as `VARCHAR` because the dataset contained blank entries that needed to be investigated before converting it to a numerical data type.

### 5.2 Checking for Missing Values and Blank Entries

The columns were examined for NULL values and blank entries. During the investigation, 11 blank entries were identified in the `Total_Charges` column.

### 5.3 Handling Blank Values

Further investigation showed that the 11 blank entries were associated with customers whose tenure was zero months.

The blank entries were converted to NULL values instead of deleting the customer records. This preserved the records while allowing the column to be converted to a numerical data type.

### 5.4 Data Type Conversion

After handling the blank entries, the `Total_Charges` column was converted from `VARCHAR` to `DECIMAL(10,2)` to support numerical analysis.

### 5.5 Standardising Senior Citizen Values

The `Senior_Citizen` column originally contained numerical values:

- 0 represented No.
- 1 represented Yes.

These values were converted into categorical labels to make the results easier to interpret.

### 5.6 Creating Tenure Groups

A new column named `Tenure_Group` was added to categorise customers according to the length of their subscriptions:

- Short: 0–12 months
- Intermediate: 13–24 months
- Long: 25 months and above

This grouping made it easier to compare churn across different customer tenure categories.

### 5.7 Standardising Contract Categories

The original contract categories were standardised to make them easier to read and interpret:

- Month-to-month → Monthly
- One year → Annually
- Two year → Biennially

### 5.8 Checking for Duplicate Records

Duplicate records were checked using `Customer_ID`, since each customer should have a unique identifier. This check was performed to identify any repeated customer records.

### 5.9 Creating the Cleaned Dataset

A separate table named `telco_churn_clean` was created using the structure and records from the raw table. The cleaning and transformation operations were performed on this table, preserving the original raw dataset.

The cleaned table was then used for the exploratory data analysis.

## 6. Exploratory Data Analysis (MySQL)

After cleaning the dataset, SQL queries were used to explore customer churn and identify patterns across different categories.

The analysis focused on:

- Overall customer churn and retention.
- Customer demographics, including gender, senior citizen status, partner status and dependents.
- Customer account information, including tenure groups, contract types, payment methods and paperless billing.
- Services used by customers, including phone service, internet service, online security, online backup, device protection, tech support and streaming services.
- Average monthly charges for customers who churned and those who remained.

## 7. Data Representation and Findings (Excel)

The results obtained from the SQL analysis were exported for further analysis and visualisation in Microsoft Excel.

PivotTables and PivotCharts were used to summarise the data and present findings across three major areas.

### 7.1 Overall Customer Churn

The analysis examined the proportion of customers who left the company compared with those who remained.

**Key finding:** [Insert your verified churn count and churn percentage here.]

### 7.2 Customer Demographics

This section examines customer churn across demographic categories, including:

- Gender
- Senior citizen status
- Partner status
- Dependents

