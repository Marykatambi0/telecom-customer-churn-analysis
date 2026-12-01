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

Tool is Excel: https://docs.google.com/spreadsheets/d/1Y2ZIgnX2pr96VEXzPgwOMiz9Gas1XBDC/edit?usp=sharing&ouid=108877314683277904918&rtpof=true&sd=true

## 4. Tools Used

- **MySQL:** Database creation, data cleaning, data transformation and exploratory data analysis.
- **Microsoft Excel:** Descriptive statistics, PivotTables, PivotCharts and dashboard development.
- **GitHub:** Project documentation and sharing of the project files.

## 5. Data Cleaning (MySQL)

Data cleaning was carried out in MySQL to prepare the dataset for analysis. A raw table was created and a separate cleaned table was used for the cleaning and transformation process.

### 5.1 Database and Table Creation

A database named `telco_churn` was created, followed by a raw table named `telco_churn_raw`. Appropriate data types were assigned to the columns.


The `Total_Charges` column was initially stored as `VARCHAR` because the dataset contained blank entries that needed to be investigated before converting it to a numerical data type.

### 5.2 Checking for Missing Values and Blank Entries

The columns were examined for NULL values and blank entries. During the investigation, 11 blank entries were identified in the `Total_Charges` column.
<img width="1667" height="638" alt="image" src="https://github.com/user-attachments/assets/f8213845-2bdc-4225-9811-f71ea5682886" />



### 5.3 Handling Blank Values

Further investigation showed that the 11 blank entries were associated with customers whose tenure was zero months.

The blank entries were converted to NULL values instead of deleting the customer records. This preserved the records while allowing the column to be converted to a numerical data type.
<img width="1637" height="538" alt="image" src="https://github.com/user-attachments/assets/f9735e84-8f19-404c-9cde-b5bea4d6c067" />


### 5.4 Data Type Conversion

After handling the blank entries, the `Total_Charges` column was converted from `VARCHAR` to `DECIMAL(10,2)` to support numerical analysis.
<img width="1501" height="696" alt="image" src="https://github.com/user-attachments/assets/abb4178d-8214-4d30-b5f0-1a719e0e10a1" />


### 5.5 Standardising Senior Citizen Values

The `Senior_Citizen` column originally contained numerical values:

- 0 represented No.
- 1 represented Yes.

These values were converted into categorical labels to make the results easier to interpret.
<img width="847" height="372" alt="image" src="https://github.com/user-attachments/assets/65c9b8f8-febd-4ce5-8db0-c06dbe110295" />


### 5.6 Creating Tenure Groups

A new column named `Tenure_Group` was added to categorise customers according to the length of their subscriptions:

- Short: 0–12 months
- Intermediate: 13–24 months
- Long: 25 months and above

This grouping made it easier to compare churn across different customer tenure categories.
<img width="782" height="433" alt="image" src="https://github.com/user-attachments/assets/604a4f3f-a6c7-4938-9cb6-7a63b83609c2" />

<img width="727" height="302" alt="image" src="https://github.com/user-attachments/assets/227836b1-2d2c-4621-98a3-b9af60166ffc" />



### 5.7 Standardising Contract Categories

The original contract categories were standardised to make them easier to read and interpret:

- Month-to-month → Monthly
- One year → Annually
- Two year → Biennially
<img width="912" height="203" alt="image" src="https://github.com/user-attachments/assets/4ee56849-9cf1-415a-97aa-5c371cc60587" />

<img width="672" height="272" alt="image" src="https://github.com/user-attachments/assets/91dcae83-8174-448b-9ed2-2c4318b54611" />


### 5.8 Checking for Duplicate Records

Duplicate records were checked using `Customer_ID`, since each customer should have a unique identifier. This check was performed to identify any repeated customer records.
<img width="1526" height="552" alt="image" src="https://github.com/user-attachments/assets/b617f15c-a059-44bb-8f20-64baa8ca9661" />

<img width="862" height="430" alt="image" src="https://github.com/user-attachments/assets/8a8d8f89-b986-4785-95b0-798bc1961bbb" />

### 5.9 Creating the Cleaned Dataset

A separate table named `telco_churn_clean` was created using the structure and records from the raw table. The cleaning and transformation operations were performed on this table, preserving the original raw dataset.

The cleaned table was then used for the exploratory data analysis.
<img width="885" height="193" alt="image" src="https://github.com/user-attachments/assets/3076c4dc-cc1e-4d0c-a4d3-a39a9d969f0f" />


## 6. Exploratory Data Analysis (MySQL)

After cleaning the dataset, SQL queries were used to explore customer churn and identify patterns across different categories.

The analysis focused on:

- Overall customer churn and retention.
- Customer demographics, including gender, senior citizen status, partner status and dependents.
- Customer account information, including tenure groups, contract types, payment methods and paperless billing.
- Services used by customers, including phone service, internet service, online security, online backup, device protection, tech support and streaming services.
- Average monthly charges for customers who churned and those who remained.

<img width="1312" height="647" alt="image" src="https://github.com/user-attachments/assets/3550ebb6-4d42-4143-8046-72184a16ad99" />

<img width="1592" height="410" alt="image" src="https://github.com/user-attachments/assets/c27e89d4-2ef3-437a-abd0-00dc0292abec" />

## 7 Descriptive Statistics in Excel

Descriptive statistics were generated in Excel for three numerical variables: Monthly_Charges, Total_Charges and Tenure.

Initially, encountered an issue when trying to generate the statistics because of blank cells in the dataset. To address this, used Excel's Go To function (Ctrl + G) to locate the blank cells and replace them with zero.

Also created a separate worksheet area to arrange the three numerical columns side by side before selecting them for analysis.

Using Excel's Data Analysis ToolPak, generated the following descriptive statistics:
<img width="627" height="395" alt="image" src="https://github.com/user-attachments/assets/1c66617e-009b-4d10-bd24-62252fa6eb4b" />

<img width="947" height="802" alt="image" src="https://github.com/user-attachments/assets/5cbaa626-8c65-4631-a89e-f47db052200e" />

<img width="481" height="222" alt="desc" src="https://github.com/user-attachments/assets/45311e6a-40ec-470f-b780-6931a21ff457" />




## 7.1 Data Representation and Findings (Excel)

The results obtained from the SQL analysis were exported for further analysis and visualisation in Microsoft Excel.

PivotTables and PivotCharts were used to summarise the data and present findings across three major areas.
