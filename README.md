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

- **Cochin** recorded the highest total customer spend, narrowly ahead of Calcutta and Bangalore
- **Camera** and **Petro** were the top two spending categories overall
- **Mid-age customers (35–55)** drove the highest total spend, ahead of Youth and Senior segments
- Spend showed clear **seasonal spikes in January, March, and May** across product categories
<img width="972" height="642" alt="image" src="https://github.com/user-attachments/assets/c9a0f38f-781b-4e9f-a1fd-501a29bd1c6d" />

<img width="677" height="502" alt="image" src="https://github.com/user-attachments/assets/e9be223f-64c5-439b-a410-8b3fd09ab0a2" />

<img width="686" height="555" alt="image" src="https://github.com/user-attachments/assets/f8df30ae-10ed-4d11-a9db-389bdc07604c" />

## 🚀 How to Run
1. Clone this repo
2. Install dependencies: `pip install pandas matplotlib seaborn`
3. Open `credit_card.ipynb` in Jupyter Notebook
