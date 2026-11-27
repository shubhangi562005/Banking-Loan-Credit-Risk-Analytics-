# Banking Loan & Credit Risk Analytics

## Project Overview
Banking Loan & Credit Risk Analytics is a Power BI project designed to analyze customer information, loan details, and payment records. The project uses three related CSV datasets to build interactive dashboards and understand loan performance, credit risk, and payment activities.

## Objectives
- Analyze customer demographics, income, and credit scores.
- Understand loan distribution by type, status, and risk category.
- Identify high-risk and defaulted loans.
- Track due amounts, paid amounts, and late payments.
- Present banking insights through interactive Power BI dashboards.

## Dataset Description

### 1. customers.csv
Contains customer demographic, employment, income, and credit score information.

**Columns:** `CustomerID`, `CustomerName`, `Age`, `Gender`, `City`, `State`, `EmploymentType`, `AnnualIncome`, `CreditScore`, `CustomerSince`

- Total Records: 100
- Total Columns: 10

### 2. loans.csv
Contains loan details, including loan type, amount, interest rate, tenure, status, and risk category.

**Columns:** `LoanID`, `CustomerID`, `LoanType`, `LoanAmount`, `InterestRate`, `TenureMonths`, `LoanStartDate`, `LoanStatus`, `Collateral`, `RiskCategory`

- Total Records: 150
- Total Columns: 10

### 3. payments.csv
Contains loan payment details, including due dates, payment dates, amounts, payment status, and payment method.

**Columns:** `PaymentID`, `LoanID`, `DueDate`, `PaymentDate`, `DueAmount`, `PaidAmount`, `PaymentStatus`, `DaysLate`, `PaymentMethod`

- Total Records: 1,083
- Total Columns: 9

## Tools & Technologies
- Microsoft Power BI Desktop
- Power Query
- DAX
- CSV datasets

## Data Preparation
- Imported all three CSV files into Power BI.
- Created relationships between Customers, Loans, and Payments using `CustomerID` and `LoanID`.
- Checked and prepared data types for analysis.
- Created measures for customer count, loan count, loan amount, credit score, and payment amounts.
- Added slicers to make the dashboards interactive.

## Data Model Relationships
- `customers[CustomerID]` → `loans[CustomerID]` (One-to-Many)
- `loans[LoanID]` → `payments[LoanID]` (One-to-Many)

## Dashboard Pages

### 1. Banking Overview
**Key Cards**
- Total Customers
- Total Loans
- Total Loan Amount
- Average Credit Score

**Charts**
- Loans by Status
- Loan Amount by Loan Type
- Customers by City

### 2. Loan & Credit Risk Analysis
**Key Cards**
- High Risk Loans
- Defaulted Loans
- Average Interest Rate

**Charts**
- Loans by Risk Category
- Loan Amount by Loan Type
- Loans by Employment Type
- Credit Score vs. Loan Amount

**Slicers**
- Loan Type
- Loan Status
- Risk Category
- Employment Type

### 3. Payment Analysis
**Key Cards**
- Total Due Amount
- Total Paid Amount
- Outstanding Payment Amount
- Late Payments

**Charts**
- Payment Status Distribution
- Monthly Payment Trend
- Paid Amount by Payment Method

**Slicers**
- Payment Status
- Payment Method
- Due Date

## Project Structure

```text
Banking Loan & Credit Risk Analytics/
│
├── customers.csv
├── loans.csv
├── payments.csv
│
├── Banking_Overview.png
├── Loan_Credit_Risk_Analysis.png
├── Payment_Analysis.png
│
└── README.md
```

## Dashboard Screenshots

### 1. Banking Overview Dashboard
![Banking Overview Dashboard](./Banking Overview Analytics Dashboard.png)

### 2. Loan & Credit Risk Analysis Dashboard
![Loan & Credit Risk Analysis Dashboard](./Loan_Credit_Risk_Analysis.png)

### 3. Payment Analysis Dashboard
![Payment Analysis Dashboard](./Payment_Analysis.png)

## Final Conclusion
This project demonstrates how Power BI can transform customer, loan, and payment data into interactive dashboards. It helps users understand customer profiles, monitor loan performance, identify credit risk, and analyze payment activities. The dashboards support clear and data-driven banking analysis.
