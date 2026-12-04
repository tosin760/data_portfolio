# Bank dataset v2: data dictionary

Four extracts from a fictional Nigerian retail bank, covering 1 Jan to 30 Nov 2026. Files are UTF-8.

## Tables
| File | Grain | Key |
|---|---|---|
| customers_messy.csv | one row per customer | customer_id (format `C0001`) |
| applications_messy.csv | one row per loan application | application_id (`APP00001`) |
| loans_messy.csv | one row per disbursed loan | Loan ID (`LN0001`), links to applications via application_id |
| transactions_messy.csv | one row per transaction | Txn ID (`TXN000001`), links to customers via Customer_ID |

## Business rules (how the source system works)
- **Amount sign:** amounts are stored as positive magnitudes. Direction comes from the transaction type: Deposit is money in; Withdrawal, Transfer, Payment and Loan Repayment are money out. Where an amount shows parentheses or a DR/CR suffix, it follows the same logic.
- **Currencies:** NGN, USD, EUR, GBP. Amounts are in the stated currency. For comparisons use: 1 USD = 1,500 NGN, 1 EUR = 1.08 USD, 1 GBP = 1.27 USD.
- **Timestamps:** values without a zone are WAT (UTC+1). Values ending in `Z` are UTC. Slashed dates are DD/MM/YYYY; dashed dates in month-first order are MM-DD-YYYY.
- **Transaction fee:** the `fee` column is the fee charged on that transaction, in the transaction's currency.
- **load_date:** the date the row was loaded into the warehouse. If a Txn ID appears more than once, the latest load_date is the correct version.
- **Loans vs applications:** the application is the source of truth for which customer a loan belongs to. A loan should only exist for an Approved application.
- **Interest rate:** an annual percentage (12.5 means 12.5%).
- **Term:** in months.
- **Loan amounts:** in the customer's home currency.
- **Statuses:** Loan status is one of Active, Closed, Delinquent, Defaulted. Transaction status is one of Completed, Pending, Failed.
