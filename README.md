# 📱 PhonePe Transaction Analysis | Power BI Dashboard

## 📌 Project Overview

This project focuses on analyzing PhonePe transaction data using Microsoft Power BI to understand digital payment trends, transaction performance, customer behavior, and service-wise transaction patterns.

The dashboard provides interactive insights into transaction volume, transaction value, payment success rates, customer demographics, and usage patterns across weekdays and weekends.

The objective is to transform raw transaction data into meaningful business insights that can support data-driven decision-making.

## 🎯 Business Objectives

- Analyze overall transaction volume and transaction value.
- Monitor successful, pending, and failed transactions.
- Understand monthly transaction trends.
- Identify the most valuable transaction service categories.
- Analyze customer distribution by age group.
- Identify top customers based on transaction value.
- Compare weekday and weekend transaction behavior.
- Evaluate overall payment success rates.

## 🛠️ Tools & Technologies

- **Microsoft Power BI** – Dashboard development and visualization
- **Microsoft Excel** – Dataset storage and data management
- **Power Query** – Data cleaning and transformation
- **DAX** – Measures and KPI calculations
- **Data Visualization** – Interactive charts and reports

## 📂 Dataset Information

**Dataset:** Phonepe-Final-Dataset.xlsx

The dataset contains two main tables:

### 1. All_Users

Contains customer-related information:

- User_ID
- Name
- Age
- Join_Date

### 2. All_Transactions

Contains transaction-related information:

- Transaction_ID
- Amount
- User_ID
- Service
- Service Type
- Payment_Status
- Reason
- Date

**Dataset Size:**
- Total Users: 110,002 records
- Total Transactions: 300,000 records

## 📊 Dashboard KPIs

The Power BI dashboard includes the following key performance indicators:

| KPI | Value |
|---|---:|
| Total Transactions | 300K |
| Total Transaction Value | ₹3.47 Billion |
| Unique Users | 108K |
| Successful Transaction Rate | 96.00% |

## 🔍 Dashboard Analysis

### 1. Monthly Transaction Analysis
- Analyzed monthly transaction volume.
- Compared transaction value across different months.
- Identified fluctuations in transaction activity throughout the year.

### 2. Payment Status Analysis
- Analyzed successful, pending, and failed transactions.
- Evaluated the overall payment success rate.

### 3. Service-wise Transaction Analysis
Analyzed transaction values across different services:

- Loans
- Insurance
- Money Transfer
- Recharge & Bills

**Key Insight:** Loan services contribute the highest transaction value.

### 4. Age Group Analysis

Analyzed customer contribution across four generations:

| Age Segment | Users |
|---|---:|
| Millennials | 40.16K |
| Gen X | 40.27K |
| Gen Z | 22.32K |
| Boomers | 4.91K |

### 5. Top 5 Customers Analysis
- Identified the top five customers based on transaction value.
- Compared their transaction contributions.

### 6. Weekday vs Weekend Analysis

| Transaction Type | Contribution |
|---|---:|
| Weekday | 71.6% |
| Weekend | 28.4% |

**Key Insight:** Transaction activity is higher on weekdays compared to weekends.

## 💡 Key Business Insights

1. PhonePe recorded approximately 300K transactions with a total transaction value of ₹3.47 billion.

2. The overall successful transaction rate is 96%.

3. Loan services contribute the highest transaction value among the analyzed service categories.

4. Gen X and Millennials represent the largest customer age segments.

5. Weekday transactions account for 71.6% of total usage, while weekends account for 28.4%.

6. The top five customers dashboard highlights the highest transaction-value contributors.

## 📁 Repository Structure

```text
PhonePe-Transaction-Analysis/
│
├── Phonepe-Final-Dataset.xlsx
│
├── Phonepe_analysis.pdf
│
├── PhonePe_Dashboard.pbix
│
└── README.md
```

## 🚀 Project Outcome

This project demonstrates how Power BI can be used to analyze large-scale digital payment data and create interactive dashboards.

It provides insights into transaction performance, customer demographics, service-wise revenue contribution, and payment behavior.

The project helped strengthen practical skills in:

- Data Cleaning and Transformation
- Data Modeling
- DAX Measures
- KPI Development
- Interactive Dashboard Design
- Business Intelligence
- Data Analysis and Storytelling


## ✅ Business Recommendations

1. **Double Down on High-Value Loan Services:**  
   Since Loans contribute the highest share of the ₹3.47 billion transaction value, introduce personalized loan offers, pre-approved eligibility banners, and streamlined in-app processing for high-engagement users—while cross-selling complementary Insurance products.

2. **Reduce the 4% Failed & Pending Transaction Rate:**  
   With a 96.00% success rate, roughly 12,000 out of 300K transactions are either pending or failed. Audit the `Reason` column to pinpoint top failure causes (e.g., bank timeouts, insufficient balance, technical errors) and deploy auto-retry prompts or instant status alerts to recover lost transactions.

3. **Boost Weekend Transaction Engagement:**  
   Weekday transactions dominate at **71.6%**, while weekends account for only **28.4%**. Launch weekend-specific cashback campaigns, bill-payment reminders, and merchant discount partnerships to balance usage across the week and lift overall transaction volume.

4. **Target Gen Z & Boomers for Growth:**  
   Gen X (40.27K) and Millennials (40.16K) form the core user base (~74% of active users). To expand reach:
   - **Gen Z (22.32K):** Promote gamified rewards, split-bill features, and micro-investments/recharges.
   - **Boomers (4.91K):** Simplify UI navigation, provide regional-language guidance, and highlight safety/trust features for utility bills and money transfers.

5. **Retain & Reward Top-Value Customers:**  
   Build a dedicated loyalty tier or priority support program for top transaction-value contributors (like the Top 5 Customers segment) to prevent churn and encourage higher repeat usage across multiple services.

6. **Optimize Infrastructure for Monthly & Weekday Peaks:**  
   Align server capacity and payment gateway bandwidth with peak monthly and weekday traffic windows to maintain high uptime and prevent transaction failures during heavy usage periods.

## 👨‍💻 Author

**Mohit Solanki**

Aspiring Data Analyst

**Skills:** Power BI | SQL | Excel | Python | Data Analytics

---

⭐ If you find this project useful, feel free to explore the repository and share your feedback!
