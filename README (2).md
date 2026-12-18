# Loan EMI Calculator – Credit Samadhan

A small, mobile-friendly loan EMI calculator built as a single-file web page (HTML, CSS, JavaScript – no installation needed).

## Features
- Inputs: loan amount, yearly interest rate, tenure in months
- Live results: monthly EMI, total interest, total payable
- Input validation with clear error messages
  - Amount: ₹1,000 to ₹10,00,00,000
  - Rate: 0% to 50% per year
  - Tenure: 1 to 360 months (whole numbers)
- Handles 0% interest
- Indian number format (₹5,00,000)
- Responsive layout, burgundy theme, Credit Samadhan branding

## Formula
EMI = P × r × (1 + r)^n / ((1 + r)^n − 1)

P = loan amount, r = yearly rate ÷ 12 ÷ 100, n = months  
Total payable = EMI × n, Total interest = Total payable − P

Example: ₹5,00,000 at 10.5% for 36 months gives EMI ₹16,251.

## Run
Open `index.html` in any browser. Optional: add `logo.png` next to it to show the logo.

## Live demo
Enable GitHub Pages (Settings → Pages → main branch) to host it.
