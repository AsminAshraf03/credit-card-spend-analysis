# credit-card-spend-analysis
Exploratory data analysis of credit card transaction data — spend patterns, repayment behavior, and profitability insights using Python &amp; Pandas.
# Credit Card Spend Analysis

Exploratory data analysis of credit card transaction data — spend patterns, repayment behavior, and profitability insights using Python & Pandas.

## 🔍 Overview
This project analyzes credit card customer transaction data to uncover spending patterns, repayment behavior, and profitability trends for a bank. The analysis simulates a real consulting engagement, answering business questions around customer segmentation, spend trends, and profitability.

## 🛠 Tools Used
- Python
- Pandas
- Matplotlib / Seaborn
- Jupyter Notebook

## 📊 Key Analysis
- **Data Cleaning**: Applied business rules to handle invalid ages, spend exceeding credit limits, and repayments exceeding limits
- **Customer & Spend Summaries**: Distinct customers, categories, average monthly spend/repayment
- **Profitability Calculation**: Monthly bank profit based on interest earned (2.9% monthly rate) on positive balances only
- **City & Product Trends**: Yearly and monthly spend breakdown by city and product type, with visualizations
- **Seasonality Analysis**: Identified monthly spend patterns across product categories
- **Custom Python Function**: Built a dynamic function to return top 10 customers by repayment amount, filterable by product type and time period (monthly/yearly)

## 📈 Sample Insights
*(Add 1-2 sentences here once you pick your best findings, e.g. "Bengaluru showed the highest average monthly spend, with Gold card holders driving 40% of total repayment volume.")*

## 🚀 How to Run
1. Clone this repo
2. Install dependencies: `pip install pandas matplotlib seaborn`
3. Open `credit_card.ipynb` in Jupyter Notebook
