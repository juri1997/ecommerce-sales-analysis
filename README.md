# E-Commerce Sales Data Analysis

## Project Overview

This project focuses on analysing an e-commerce retail dataset using Python to identify sales trends, understand product performance, and evaluate profitability across different categories and regions.

Exploratory Data Analysis (EDA) was performed to discover meaningful patterns in sales, profit, quantity, discounts, and customer orders. Data visualisations were created to present the findings clearly.

## Objectives

- Analyse overall sales and profit performance.
- Identify the most and least profitable product categories.
- Compare sales and profit across different regions.
- Understand monthly sales trends.
- Analyse product and sub-category performance.
- Explore the relationship between discounts and profit.
- Identify correlations between numerical variables.

## Dataset

- **Dataset:** Sample Superstore Dataset
- **Records:** 9,994
- **Columns:** 21
- **Format:** CSV

The dataset contains order details, customer information, product categories, sales, quantity, discounts, and profit.

**Dataset Source:** [Sample Superstore Dataset – Kaggle](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final)

## Technologies Used

- Python
- Pandas – Data manipulation and analysis
- NumPy – Numerical operations
- Matplotlib – Data visualisation
- Seaborn – Statistical visualisation
- Google Colab – Development environment

## Project Workflow

1. **Data Loading:** Imported the dataset using Pandas.
2. **Data Exploration:** Examined dataset structure, data types, and statistical summaries.
3. **Data Cleaning:** Checked for missing values and duplicate records.
4. **Data Preprocessing:** Converted date columns into datetime format and extracted year, month, month-year, and shipping duration.
5. **Exploratory Data Analysis:** Analysed sales, profit, orders, customers, categories, regions, and discounts.
6. **Data Visualisation:** Created charts to identify trends and patterns.
7. **Exporting:** Saved the processed dataset as a CSV file.

## Key Performance Indicators (KPIs)

| Metric | Result |
|---|---:|
| Total Sales | $2,297,200.86 |
| Total Profit | $286,397.02 |
| Total Orders | 5,009 |
| Total Customers | 793 |
| Total Quantity Sold | 37,873 |
| Overall Profit Margin | 12.47% |

## Key Analysis and Findings

### 1. Category Analysis
- Technology recorded the highest sales and profit.
- Office Supplies contributed a significant amount of profit.
- Furniture had relatively low profit compared with its sales.

### 2. Regional Analysis
- West recorded the highest sales and profit.
- South recorded the lowest sales.
- West also had the highest regional profit margin.

### 3. Product Analysis
- Copiers were the most profitable sub-category.
- Tables recorded the lowest profit.
- The top 10 products were identified based on total sales.

### 4. Monthly Sales Analysis
Monthly sales were analysed to understand changes and trends in sales performance over time.

### 5. Discount Analysis
Higher discount levels were associated with negative aggregate profit in several discount groups. This highlights the importance of evaluating discount strategies carefully.

### 6. Correlation Analysis
A correlation heatmap was used to examine relationships between sales, quantity, discount, and profit.

## Project Visualizations

### 1. Sales by Category
![Sales by Category](charts/sales_by_category.png)

### 2. Profit by Category
![Profit by Category](charts/profit_by_category.png)

### 3. Sales by Region
![Sales by Region](charts/sales_by_region.png)

### 4. Profit by Region
![Profit by Region](charts/profit_by_region.png)

### 5. Monthly Sales Trend
![Monthly Sales Trend](charts/monthly_sales_trend.png)

### 6. Profit by Sub-Category
![Profit by Sub-Category](charts/profit_by_subcategory.png)

### 7. Discount vs Profit
![Discount vs Profit](charts/discount_vs_profit.png)

### 8. Correlation Heatmap
![Correlation Heatmap](charts/correlation_heatmap.png)

## Repository Structure

```text
ecommerce-sales-analysis/
│
├── charts/
│   ├── correlation_heatmap.png
│   ├── discount_vs_profit.png
│   ├── monthly_sales_trend.png
│   ├── profit_by_category.png
│   ├── profit_by_region.png
│   ├── profit_by_subcategory.png
│   ├── sales_by_category.png
│   └── sales_by_region.png
│
├── Ecommerce_Sales_Analysis.ipynb
├── README.md
├── Sample - Superstore.csv
└── cleaned_superstore_data.csv
```


## How to Run the Project

1. Clone or download this repository.
2. Open `Ecommerce_Sales_Analysis.ipynb` using Google Colab or Jupyter Notebook.
3. Upload the `Sample - Superstore.csv` dataset to the environment.
4. Ensure the dataset path in the notebook is correct.
5. Run all cells to perform the analysis and generate visualisations.

## Conclusion

This project demonstrates how Python can be used for exploratory data analysis to understand business performance. The analysis highlights differences in sales and profitability across categories and regions, identifies product-level trends, and explores the relationship between discounts and profit.

The findings can help businesses better understand their sales performance and make more informed decisions.

## Author

**CSE Student | Aspiring Data Analyst**


