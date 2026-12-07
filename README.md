# Creadit-SamaPrep
# Loan EMI Calculator (React)

A clean, responsive Loan EMI Calculator component built with React.

## Features
- **Inputs:** Loan Amount (₹), Annual Interest Rate (%), and Loan Tenure (Months or Years).
- **Input Validation:** Ensures positive numeric values, valid interest rate bounds, and whole-number tenure limits with clear inline error messages.
- **Outputs:** Displays Monthly EMI, Principal Amount, Total Interest Payable, and Total Payment formatted in Indian Rupees (`en-IN`).

## Formula Used
$$\text{EMI} = \frac{P \times r \times (1 + r)^n}{(1 + r)^n - 1}$$
Where:
- $P$ = Principal loan amount
- $r$ = Monthly interest rate ($\text{Annual Rate} / 12 / 100$)
- $n$ = Loan tenure in months

## Run Locally
1. `npm install`
2. `npm start`
