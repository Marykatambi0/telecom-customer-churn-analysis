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

## 8. Data Presentation and Visualisation (Microsoft Excel)

After completing the data cleaning and SQL analysis, the dataset was exported to Microsoft Excel for further analysis and visualisation.

PivotTables and PivotCharts were used to organise the data, compare customer categories and present the distribution of customers who stayed and those who churned. The presentations were grouped into the following areas.

### 8.1 Customer Churn: Stayed vs Leave

A PivotTable and horizontal bar chart were created to show the percentage distribution of customers who stayed with the company and those who discontinued their subscriptions.

The presentation showed:
- Stayed (No): 73.46%
- Churned (Yes): 26.54%

The chart was titled *Stay vs Leave* to provide a visual comparison of the two customer groups.
<img width="1018" height="483" alt="image" src="https://github.com/user-attachments/assets/d79fb8a0-406d-403e-94c0-47c0a3190efb" />


### 8.2 Tenure Distribution: Stayed vs Churned

A PivotTable and bar chart were created to compare customer retention and churn across three tenure groups: Short, Intermediate and Long.

The PivotTable displayed the number of customers who stayed and those who churned within each tenure category.

<img width="971" height="471" alt="image" src="https://github.com/user-attachments/assets/43b8e097-90df-4361-b27d-b8ffc078afb7" />


### 8.3 Gender and Tenure Distribution: Stayed vs Churned

A PivotTable and chart were created to examine customer churn by gender and tenure group.

The presentation compared male and female customers across the Short, Intermediate and Long tenure categories, showing the number of customers who stayed and those who churned in each group.
<img width="1042" height="661" alt="image" src="https://github.com/user-attachments/assets/c8fba113-1d4f-47a7-a79a-421b282d8575" />

### 8.4 Service Distribution Among Churned Customers

PivotTables and charts were used to examine the services associated with customers who churned. The Churn filter was set to Yes to focus on the 1,869 customers who discontinued their subscriptions.

The services presented included:

<img width="1012" height="660" alt="image" src="https://github.com/user-attachments/assets/bd528e39-80dc-4535-a4d2-47e2da6fd29e" />

<img width="1547" height="212" alt="image" src="https://github.com/user-attachments/assets/4a0ed231-82e3-4bbf-9dff-643200dcdec8" />


The charts displayed the customer counts across the different service categories.

### 8.5 Customer Account Information

PivotTables and charts were created to present customer account characteristics across the dataset.

The variables examined included:

- Contract type
- Payment method
- Paperless billing
- Tenure group

<img width="1097" height="501" alt="image" src="https://github.com/user-attachments/assets/52a705c7-e596-44e0-8c09-39f78a8427d9" />

The charts showed the distribution of customers across the different account categories.


### 8.6 Customer Demographic Distribution

PivotTables and charts were used to present the demographic distribution of the 7,043 customers.

The categories examined included:

- Gender
- Partner status
- Dependents
- Senior citizen status

<img width="916" height="411" alt="image" src="https://github.com/user-attachments/assets/6f8b0784-43b0-4466-9a02-6f4d0b45140a" />


### 8.7 Demographic Distribution Among Churned Customers

A separate set of PivotTables and charts was created using the Churn filter set to Yes.

This presentation focused on the demographic characteristics of the 1,869 customers who churned, covering gender, partner status, senior citizen status and dependents.
<img width="1441" height="673" alt="image" src="https://github.com/user-attachments/assets/361716a1-7726-4f23-bc28-07b9859403fc" />


### 8.8 Service and Account Visualisations

Additional PivotTables and charts were used to present service and account information, allowing the different customer categories to be viewed separately and compared through Excel visualisations.
<img width="972" height="596" alt="image" src="https://github.com/user-attachments/assets/90e7fc43-248c-43ed-ac55-6b6eb67aaec5" />

<img width="1073" height="623" alt="image" src="https://github.com/user-attachments/assets/b9a34c2d-3bbe-4fbf-b829-21931ce9abf8" />

You're right. Let's continue from where we stopped. The recommendations are for the **SQL analysis we completed**, with the Excel charts supporting the findings. I'll keep the numbering starting at 8.9.

### **8.9 Overall Customer Churn**

The SQL analysis identified 1,869 customers who churned, representing 26.54% of the total 7,043 customers. The remaining 5,174 customers (73.46%) stayed with the company.

**Recommendation:** The company should strengthen its customer retention strategy and regularly monitor customer behaviour to identify potential churn early.

### **8.10 Customer Tenure**

The analysis showed that customers with shorter tenure were more likely to churn than customers who had stayed with the company for longer.

- Short tenure: 1,037 churned customers.
- Intermediate tenure: 294 churned customers.
- Long tenure: 538 churned customers.

**Recommendation:** Focus retention efforts on new customers through effective onboarding, regular engagement and early identification of dissatisfaction.

### **8.11 Gender Distribution**

The SQL results showed 939 female customers and 930 male customers among those who churned. The difference between the two groups was small.

**Recommendation:** Gender should not be treated as a major factor in retention decisions. The company should focus more on customer tenure, contract type and service experience.

### **8.12 Customer Account Information**

The analysis showed that month-to-month contract customers accounted for the highest number of churned customers (1,655), compared with annual contracts (166) and biennial contracts (48).

Electronic check users also accounted for a notable number of churned customers.

**Recommendation:** The company should encourage customers to consider longer-term contracts and investigate possible challenges associated with electronic check payments.

### **8.13 Customer Demographics**

The analysis showed higher churn among customers without partners and those without dependents. Senior citizens also recorded a higher churn rate than non-senior customers.

**Recommendation:** The company should explore targeted engagement strategies that address the needs and service expectations of these customer groups.

### **8.14 Internet and Phone Services**

The analysis showed that fibre optic customers accounted for the largest number of churned customers among internet service categories. Most churned customers also had phone service.

**Recommendation:** The company should investigate customer satisfaction with fibre optic services, particularly service reliability, pricing and overall value.

### **8.15 Additional Services**

The analysis highlighted the importance of additional services such as online security, online backup, device protection and technical support. Among churned customers, 1,446 did not have technical support, while 310 had the service.

**Recommendation:** The company should review how additional services are packaged, communicated and offered to customers. It should also explore ways to improve access to technical support.

### **8.16 Summary of Recommendations**

Based on the SQL and Excel analysis , the company should:

1. Strengthen customer retention and early churn identification.
2. Improve onboarding and engagement for customers with shorter tenure.
3. Encourage longer-term contract subscriptions.
4. Review the payment experience for electronic check users.
5. Develop targeted engagement strategies for customer groups with higher churn.
6. Investigate customer satisfaction with fibre optic services.
7. Improve the accessibility and value of additional services, particularly technical support.

These are the sections we can continue working with. One important distinction: the service findings above describe the number of churned customers in each category; they do not, by themselves, prove that those customers had a higher likelihood of churning.

### 8.17 Excel Dashboard

The individual charts were arranged into an Excel dashboard to provide a consolidated presentation of the analysis.

The dashboard grouped the visualisations under three main areas:

- **Account:** Contract type, payment method and tenure.
- **Demographic:** Gender, partner status, senior citizen status and dependents.
- **Service:** Phone service, internet service and other subscribed services.
<img width="1362" height="693" alt="image" src="https://github.com/user-attachments/assets/b7371a17-51cd-4704-ab23-6ec98c4bef7c" />


The dashboard provided a single view of the customer information and churn-related visualisations developed in Excel.
