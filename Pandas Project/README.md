# Nigerian Retail Banking Analytics | Python & Pandas

**Project Status:** In Progress  
**Project Type:** Data Cleaning, Exploratory Data Analysis (EDA), Data Integration and Business Analytics  
**Tools:** Python, Pandas, Matplotlib, Jupyter Notebook, Git and GitHub  
**Domain:** Nigerian Retail Banking  
**Data:** Fictional banking datasets

---

## 1. Project Overview

This project is an end-to-end data analytics project using four fictional datasets from a Nigerian retail bank:

1. Customers
2. Transactions
3. Applications
4. Loans

The project focuses on cleaning, transforming, validating and analysing multiple related banking datasets to generate insights into customer behaviour, transaction performance and lending activities.

The datasets contain realistic data-quality challenges, including missing values, duplicate records, inconsistent naming conventions, mixed date formats, currency variations, inconsistent numerical formats and invalid records.

The objective is to transform these raw datasets into reliable analytical tables and combine them to answer meaningful business questions.

The project follows a structured analytical workflow:

**Raw Data → Data Inspection → Data Cleaning → Data Validation → Exploratory Data Analysis → Data Integration → Business Insights**

Rather than analysing each dataset in isolation, the project will progressively integrate the four datasets to provide a broader view of banking operations and customer behaviour.

## 2. Business Objectives

The main objectives are to:

- Improve data quality across multiple banking datasets.
- Identify and resolve missing values, duplicates and inconsistent records.
- Analyse transaction patterns and banking channel performance.
- Evaluate branch-level transaction performance.
- Understand customer activity and transaction behaviour.
- Analyse customer loan applications and lending decisions.
- Examine loan distribution, outstanding balances and loan status.
- Integrate customer, transaction, application and loan records.
- Generate actionable insights to support banking operations and decision-making.

## 3. Project Datasets

The project contains four datasets, each representing a different area of retail banking.

### A. Customers Dataset

The customer dataset contains 412 customer records and 11 columns.

It provides information about customer profiles, demographics and segmentation.

| Column | Description |
|---|---|
| customer_id | Unique customer identifier |
| Full Name | Customer's full name |
| Segment | Customer segment |
| City | Customer location |
| Join Date | Date the customer joined the bank |
| DOB | Customer date of birth |
| income_band | Customer income category |
| home_currency | Customer's home currency |
| KYC Status | Customer verification status |
| Email | Customer email address |
| Phone | Customer phone number |

**Planned analysis:**
- Customer distribution by segment and location.
- Customer age and income-band analysis.
- Customer tenure analysis.
- Customer activity by segment.
- Customer transaction value and frequency.
- Customer behaviour in relation to loan applications and loans.

**Current status:** Initial inspection completed; data cleaning and duplicate customer ID investigation are in progress.

### B. Transactions Dataset

The transaction dataset consists of four extracts covering **1 January to 30 November 2026**.

The consolidated and cleaned dataset contains 4,497 transaction records.

It provides information about banking activities, including transaction type, amount, channel, branch and processing status.

| Column | Description |
|---|---|
| txn_id | Unique transaction identifier |
| customer_id | Customer identifier |
| txn_timestamp | Transaction date and time |
| txn_type | Type of transaction |
| amount | Original transaction amount |
| currency | Transaction currency |
| balance_after | Account balance after transaction |
| fee | Transaction fee |
| branch | Banking branch |
| channel | Transaction channel |
| status | Transaction processing status |
| load_date | Warehouse record load date |
| notes | Additional transaction information |

**Analysis completed so far:**
- Transaction activity over time.
- Transaction performance by banking channel.
- Mobile transaction performance by transaction type.
- Cross-channel transaction performance.
- Branch transaction performance.
- Transaction failures by branch and transaction type.

**Current status:** Initial data cleaning and exploratory analysis completed. Further customer-level analysis and data integration are planned.

### C. Applications Dataset

The applications dataset contains 263 records and 7 columns.

It captures customer loan applications and the decisions made on those applications.

| Column | Description |
|---|---|
| application_id | Unique application identifier |
| customer_id | Customer identifier |
| Application Date | Date the loan application was submitted |
| Product | Loan product requested |
| Requested Amount | Amount requested by the applicant |
| Decision | Application decision |
| Decision Date | Date the application decision was made |

**Initial data-quality observations:**
- Inconsistent application decision labels, such as `Approved`, `APPROVED`, `approved` and `Accepted`.
- Variations in product naming and capitalization.
- Multiple date formats in Application Date and Decision Date.
- Requested Amount contains currency symbols, commas and numeric values.
- Customer IDs contain inconsistent capitalization.

**Planned analysis:**
- Loan application volume over time.
- Application distribution by loan product.
- Approval, rejection and decline rates.
- Requested loan amounts by product.
- Application decision turnaround time.
- Application outcomes by customer segment and income band.
- Customer application history.

**Current status:** Initial inspection completed; cleaning and standardisation pending.

### D. Loans Dataset

The loans dataset contains loan-level information, including loan identifiers, loan terms, interest rates, disbursement dates and outstanding balances.

The displayed dataset structure contains 11 columns.

| Column | Description |
|---|---|
| Loan ID | Unique loan identifier |
| application_id | Related loan application identifier |
| Customer_ID | Customer identifier |
| Loan Type | Type of loan issued |
| Principal | Original loan principal |
| Interest Rate | Loan interest rate |
| Term | Loan duration |
| Disbursement Date | Date the loan was disbursed |
| Status | Current loan status |
| Outstanding Balance | Remaining loan balance |
| Currency | Loan currency |

**Initial data-quality observations:**
- Inconsistent loan ID capitalization.
- Inconsistent customer ID formatting.
- Loan Type contains variations in capitalization.
- Principal and Outstanding Balance contain currency symbols, commas and numeric values.
- Interest Rate contains different representations, including percentage strings, decimals and whole numbers.
- Term contains different formats, such as `12`, `6M`, `24 months` and `3 yrs`.
- Disbursement Date contains multiple date formats.
- Loan Status contains variations such as `ACTIVE`, `Active` and `Open`.
- Multiple currencies are present, including NGN and USD.

**Planned analysis:**
- Loan distribution by type.
- Total principal disbursed.
- Outstanding loan balances.
- Loan status distribution.
- Average loan size by product.
- Interest rate comparisons.
- Loan term analysis.
- Loan exposure by customer segment and location.
- Loan application-to-disbursement analysis.

**Current status:** Initial inspection completed; cleaning and standardisation pending.

---

## 4. Data Cleaning and Preparation

Each dataset has a dedicated Jupyter Notebook for inspection, cleaning and validation.

### Transactions Dataset — Cleaning Completed

The following activities have been performed:

**1. Data inspection**
- Inspected dataset dimensions, data types and missing values.
- Investigated inconsistent categorical values.
- Examined numerical fields and timestamp formats.

**2. Duplicate identification and resolution**
- Identified exact duplicate records.
- Investigated repeated transaction IDs.
- Used the documented warehouse load date to retain the latest version of repeated transaction records.
- Validated transaction ID uniqueness.

**3. Transaction type standardisation**

Standardised inconsistent transaction labels and abbreviations into consistent categories:

- Payment
- Deposit
- Withdrawal
- Transfer
- Loan Repayment

**4. Currency standardisation and conversion**

Standardised currency labels into NGN, USD, GBP and EUR.

Converted transaction amounts into Nigerian Naira using the exchange rates supplied in the dataset documentation.

**5. Numerical data cleaning**
- Removed unnecessary currency symbols and thousands separators.
- Converted financial columns into appropriate numerical data types.
- Created cleaned transaction amount and balance columns.
- Preserved missing financial values instead of automatically replacing them with zero.

**6. Transaction direction**

Created a transaction direction classification based on documented transaction types:

- Deposit: Money In
- Withdrawal: Money Out
- Transfer: Money Out
- Payment: Money Out
- Loan Repayment: Money Out

Created NGN-normalised and signed transaction amount fields.

**7. Timestamp cleaning**
- Parsed multiple date and time formats.
- Standardised timestamps to Nigerian local time where timezone information was available.
- Identified invalid and missing timestamps.
- Investigated historical and future-dated records outside the reporting period.
- Created validated timestamps for time-based analysis.

**8. Data validation**
- Checked transaction ID uniqueness.
- Investigated missing values.
- Validated date ranges and currency mappings.
- Prepared the cleaned dataset for exploratory analysis.

### Customers, Applications and Loans — Cleaning Pending

The remaining datasets will undergo similar cleaning procedures, adapted to their specific data types and business rules.

Planned activities include:

- Standardising column names.
- Investigating duplicate identifiers.
- Handling missing values.
- Standardising categorical fields.
- Parsing date columns.
- Cleaning numerical and financial fields.
- Validating identifiers and relationships across datasets.
- Creating clean analytical versions while preserving original data.

---

## 5. Exploratory Data Analysis — Transactions

The initial EDA focused on understanding transaction patterns, channel reliability and branch performance.

### Analysis 1: Transaction Trends Over Time

Monthly transaction activity was examined between January and November 2026.

**Key findings:**
- November recorded the highest transaction volume, with 461 transactions.
- February recorded the lowest transaction volume, with 382 transactions.
- Monthly transaction volumes ranged from 382 to 461.

**Data-quality observation:** February and July recorded unusually high aggregate transaction values compared with other months. These figures require further investigation before being used for financial conclusions.

### Analysis 2: Transaction Performance by Banking Channel

Transactions were grouped by channel and processing status.

Completed transactions were classified as successful, Failed and Declined transactions as unsuccessful, while Pending transactions were kept separate.

| Channel | Total Transactions | Successful | Unsuccessful | Pending | Success Rate | Failure Rate |
|---|---:|---:|---:|---:|---:|---:|
| ATM | 378 | 355 | 12 | 11 | 93.92% | 3.17% |
| Branch | 926 | 888 | 18 | 20 | 95.90% | 1.94% |
| Mobile | 1,535 | 1,360 | 129 | 46 | 88.60% | 8.40% |
| Online | 1,583 | 1,503 | 44 | 36 | 94.95% | 2.78% |
| Web | 75 | 71 | 3 | 1 | 94.67% | 4.00% |

**Key findings:**
- Online recorded the highest transaction volume, with 1,583 transactions.
- Mobile had the highest failure rate at 8.40%.
- Branch recorded the highest success rate at 95.90%.
- Mobile recorded 129 unsuccessful transactions.

**Business implication:** Mobile banking requires further investigation to understand the causes of its comparatively high transaction failure rate.

### Analysis 3: Mobile Transaction Performance by Transaction Type

| Transaction Type | Total Transactions | Unsuccessful | Failure Rate | Success Rate |
|---|---:|---:|---:|---:|
| Transfer | 237 | 29 | 12.24% | 82.70% |
| Deposit | 306 | 36 | 11.76% | 82.35% |
| Payment | 440 | 51 | 11.59% | 85.45% |
| Withdrawal | 103 | 6 | 5.83% | 91.26% |
| Loan Repayment | 449 | 7 | 1.56% | 98.44% |

**Key findings:**
- Transfers had the highest Mobile failure rate at 12.24%.
- Payments recorded the highest number of unsuccessful transactions (51).
- Deposits had a failure rate of 11.76%.
- Loan Repayments had the highest success rate at 98.44%.

### Analysis 4: Cross-Channel Transaction Type Comparison

| Transaction Type | Worst-Performing Channel | Failure Rate |
|---|---|---:|
| Deposit | Mobile | 11.76% |
| Loan Repayment | Web | 13.33% |
| Payment | Mobile | 11.59% |
| Transfer | Mobile | 12.24% |
| Withdrawal | Mobile | 5.83% |

**Key finding:** Mobile was the worst-performing channel for four of the five transaction types.

Web Loan Repayments had a 13.33% failure rate, but the relatively small transaction volume means this result should be interpreted cautiously.

### Analysis 5: Branch Transaction Performance

| Branch | Total Transactions | Unsuccessful | Failure Rate | Success Rate |
|---|---:|---:|---:|---:|
| Lagos Island | 993 | 55 | 5.54% | 91.94% |
| Port Harcourt | 661 | 32 | 4.84% | 91.23% |
| Abuja Central | 949 | 45 | 4.74% | 93.47% |
| Kano | 867 | 34 | 3.92% | 93.66% |
| Ikeja | 1,027 | 40 | 3.89% | 93.67% |

**Key findings:**
- Lagos Island had the highest failure rate at 5.54%.
- Ikeja processed the highest number of transactions (1,027).
- Ikeja also recorded the lowest failure rate at 3.89%.
- Port Harcourt had the lowest success rate at 91.23%.

### Analysis 6: Transaction Failures by Branch and Transaction Type

| Branch | Highest-Failure Transaction Type | Failure Rate |
|---|---|---:|
| Abuja Central | Deposit | 7.32% |
| Ikeja | Payment | 5.53% |
| Kano | Deposit | 6.99% |
| Lagos Island | Payment | 8.91% |
| Port Harcourt | Transfer | 8.16% |

**Key finding:** Transaction failure patterns differ across branches. Deposits were the weakest transaction type in Abuja Central and Kano, Payments in Ikeja and Lagos Island, and Transfers in Port Harcourt.

---

## 6. Planned Integrated Analysis

A major part of this project is combining the four datasets to answer questions that cannot be fully investigated using individual datasets.

### Dataset relationships

The expected relationships between the datasets are:

| Dataset | Relationship Key | Connected Dataset |
|---|---|---|
| Customers | customer_id | Transactions |
| Customers | customer_id | Applications |
| Customers | customer_id | Loans |
| Applications | application_id | Loans |

The intended relationship structure is:

```text
                 CUSTOMERS
                     |
          customer_id relationships
             /       |       \
            /        |        \
    TRANSACTIONS APPLICATIONS  LOANS
                       |
                 application_id
                       |
                      LOANS
```

These relationships will be validated during data integration. Duplicate identifiers, unmatched records and one-to-many relationships will be investigated before merging.

### Planned business questions

**Customer Analytics**
- Which customer segments generate the highest transaction value?
- Which customers are the most active?
- How does customer location relate to transaction activity?
- What is the relationship between customer tenure and transaction behaviour?
- How do income bands relate to transaction values?

**Loan Application Analytics**
- What proportion of applications are approved, rejected or declined?
- Which loan products receive the most applications?
- Which customer segments submit the most applications?
- What is the average requested loan amount?
- How long does the bank take to make application decisions?

**Loan Portfolio Analytics**
- Which loan products account for the highest principal disbursement?
- What is the total outstanding loan balance?
- Which customer segments have the highest loan exposure?
- What is the distribution of active, delinquent and other loan statuses?
- How do interest rates and loan terms vary across loan products?

**Combined Banking Analytics**
- Which customers transact most frequently and also hold loans?
- Do customers with approved applications have higher transaction activity?
- How does loan status relate to customer transaction behaviour?
- Which customer segments contribute most to transaction activity and lending?
- What patterns emerge when customer profiles, transactions and loan information are combined?

---

## 7. Business Recommendations

Based on the transaction analysis completed so far:

1. Investigate Mobile banking reliability, particularly Transfers, Deposits and Payments.
2. Investigate Lagos Island's comparatively high transaction failure rate.
3. Examine branch-specific transaction issues rather than assuming all branches experience the same problems.
4. Monitor transaction outcomes separately, keeping Pending transactions distinct from Failed and Declined transactions.
5. Investigate unusually high monthly transaction values before drawing financial conclusions.

Further recommendations will be developed after customer, application and loan analysis.

---

## 8. Tools and Technical Skills

| Tool / Technology | Application |
|---|---|
| Python | Data processing and analysis |
| Pandas | Data cleaning, transformation, merging and aggregation |
| Matplotlib | Data visualisation |
| Jupyter Notebook | Interactive analysis and documentation |
| Git | Version control |
| GitHub | Project tracking and portfolio presentation |

**Skills demonstrated and being developed:**
- Data inspection and profiling
- Missing-value investigation
- Duplicate identification and resolution
- String and categorical standardisation
- Date and time manipulation
- Financial data cleaning
- Currency conversion
- Data validation
- Exploratory Data Analysis
- DataFrame merging and integration
- GroupBy and aggregation
- KPI calculation
- Data visualisation
- Business insight generation
- Technical documentation

---

## 9. Repository Structure

Each dataset has its own folder, Jupyter Notebook and data folder.

The intended structure is:

```text
Pandas Project/
│
├── README.md
│
├── Applications/
│   ├── Applications.ipynb
│   └── data/
│       └── applications_messy.csv
│
├── Customers/
│   ├── Customers.ipynb
│   └── data/
│       └── customers_messy.csv
│
├── Loans/
│   ├── Loans.ipynb
│   └── data/
│       └── loans_messy.csv
│
└── Transactions/
    ├── Transactions.ipynb
    └── data/
            └──raw/
               └── transactions_messy.csv
            └──clean/
                └──transaction_analysis.csv
                └── transactions_clean.csv
```

Cleaned datasets and visualisations can be added as the project develops.

**Note:** The filenames shown above are illustrative. The actual filenames will reflect the files in the repository.

---

## 10. How to Run the Project

Clone the repository:

```bash
git clone https://github.com/tosin760/data_portfolio.git
```

Navigate to the project folder:

```bash
cd "data_portfolio/Pandas Project"
```

Install the required libraries:

```bash
pip install pandas matplotlib jupyter
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open the relevant dataset folder and run its notebook.

**Data availability:** The raw CSV files may be excluded from the public repository. If so, users will need authorised access to the fictional source datasets to reproduce the analysis.

---

## 11. Project Roadmap

| Stage | Activity | Status |
|---|---|---|
| 1 | Transaction data cleaning | Completed |
| 2 | Transaction exploratory analysis | Initial analysis completed |
| 3 | Customer data inspection and cleaning | In progress |
| 4 | Applications data cleaning | Pending |
| 5 | Loans data cleaning | Pending |
| 6 | Dataset integration and validation | Pending |
| 7 | Customer and lending analytics | Pending |
| 8 | Consolidated visualisations and reporting | Pending |

---

## 12. Conclusion

This project demonstrates how multiple raw banking datasets can be transformed into structured analytical resources for business decision-making.

The initial transaction analysis has revealed differences in transaction reliability across banking channels, transaction types and branches.

The next stages will expand the analysis by integrating customer profiles, loan applications and loan records. This will provide a more comprehensive view of customer behaviour, lending activities and banking operations.

The repository documents the complete process, including data-cleaning decisions, analytical methods, findings and lessons learned.

---

**Author:** Tosin Ogundele  
**GitHub:** [tosin760](https://github.com/tosin760)  
**Repository:** [Nigerian Retail Banking Analytics — Pandas Project](https://github.com/tosin760/data_portfolio/tree/main/Pandas%20Project)

*This is an ongoing portfolio project. The README and findings will be updated as each dataset is cleaned, analysed and integrated.*