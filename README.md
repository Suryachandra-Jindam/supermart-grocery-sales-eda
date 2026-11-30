# supermart-grocery-sales-eda
Exploratory Data Analysis of Supermart Grocery Sales using EDA, including data cleaning, sales, profit, product, discount and geographic analysis.
# Supermart Grocery Sales – Exploratory Data Analysis (EDA)

## 1. Project Overview

This project focuses on Exploratory Data Analysis (EDA) of Supermart Grocery Sales data using Microsoft Power BI.

The main objective is to analyze grocery sales, profit, product categories, discounts and geographic performance to identify useful business insights and support better decision-making.

## 2. Dataset Information

- **Dataset:** Supermart Grocery Sales
- **Total Records:** 9,994
- **Total Columns:** 11
- **Date Range:** 2015–2018
- **Geographic Coverage:** Tamil Nadu, India

### Dataset Columns

- Order ID
- Customer Name
- Category
- Sub Category
- City
- Order Date
- Region
- Sales
- Discount
- Profit
- State

## 3. Tools and Technologies

- Microsoft Power BI
- Power Query
- DAX
- Microsoft Excel
- GitHub

## 4. Data Cleaning and Preprocessing

The following data preparation activities were performed:

- Checked missing values.
- Checked duplicate records.
- Verified column names.
- Corrected data types.
- Converted Order Date into date format.
- Verified numerical columns such as Sales, Profit and Discount.
- Created calculated measures for business analysis.

## 5. Key Performance Indicators (KPIs)

- **Total Sales:** ₹1,49,56,982
- **Total Profit:** ₹37,47,121.20
- **Total Orders:** 9,994
- **Average Sales:** ₹1,496.60
- **Average Profit:** ₹374.94
- **Profit Margin:** 25.05%

### KPI Formulas

**Total Sales**
```dax
Total Sales = SUM('Supermart Grocery Sales'[Sales])
```

**Total Profit**
```dax
Total Profit = SUM('Supermart Grocery Sales'[Profit])
```

**Total Orders**
```dax
Total Orders = DISTINCTCOUNT('Supermart Grocery Sales'[Order ID])
```

**Profit Margin**
```dax
Profit Margin =
DIVIDE([Total Profit], [Total Sales], 0)
```

## 6. Exploratory Data Analysis

The following analysis is included in this project:

### A. Overall Sales Performance
- Total sales and total profit.
- Category contribution to sales.
- Sales trends over time.
- Region-wise sales performance.

### B. Product Performance
- Category-wise sales.
- Subcategory-wise sales.
- Product performance comparison.
- Sales and profit analysis.

### C. Profit and Discount Analysis
- Category-wise profit.
- Region-wise profit.
- Discount distribution.
- Relationship between discount and profit.

### D. Geographic Performance
- City-wise sales.
- Region-wise sales.
- Geographic sales and profit comparison.

## 7. Key Findings

1. Total sales are approximately ₹1.50 crore.
2. Total profit is approximately ₹37.47 lakh.
3. West region generates the highest sales.
4. Eggs, Meat & Fish is the highest-sales category.
5. Sales and profit have a positive correlation.

## 8. Business Recommendations

1. Focus on high-performing product categories to improve sales.
2. Monitor discount strategies to maintain profitability.
3. Study regional sales performance to identify business opportunities.
4. Investigate products and locations with comparatively low profit.

## 9. Project Limitations

- The dataset covers only Tamil Nadu.
- Payment method information is not available.
- Order status information is not available.
- Fulfilment details are not available.
- Quantity information is not available.

## 10. Project Structure

```text
supermart-grocery-sales-eda/
│
├── README.md
│
├── Dataset/
│   └── Supermart_Grocery_Sales.csv
│
├── PowerBI/
│   └── Supermart_EDA.pbix
│
└── Visualizations/
    └── EDA_Dashboard.png
```

## 11. Conclusion

This project demonstrates the use of Microsoft Power BI for Exploratory Data Analysis. It helps understand sales performance, product trends, profitability, discounts and geographic performance through data visualization and business insights.

---

**Project Category:** Data Analytics

**Tool Used:** Microsoft Power BI

**Author:** Suryachandra Jindam
