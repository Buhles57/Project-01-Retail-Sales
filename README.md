# 📊 Retail Sales Data Analysis

## Project Overview

This project focuses on analysing retail sales data to identify business trends, evaluate product performance, and generate meaningful insights that can support data-driven decision-making.

The project uses a fictional retail dataset from **RetailPro** containing transaction information, product categories, sales regions, quantities and unit prices.

The analysis begins in Microsoft Excel, with plans to extend the same analysis using SQL and Python to demonstrate practical data analytics skills across multiple tools.

---

## 🎯 Business Problem

Retail businesses need to understand which products generate the most revenue, which regions perform best, and how sales change over time.

The objective of this project is to transform raw transaction data into useful business information that can help management understand sales performance and identify potential areas for improvement.

## Project Objectives

- Analyse overall sales revenue and transaction performance.
- Identify the highest- and lowest-revenue products.
- Compare sales performance across product categories.
- Evaluate regional sales performance.
- Investigate monthly revenue trends.
- Identify and address data-quality issues.
- Develop visualisations that communicate business findings.
- Provide evidence-based business recommendations.

---

## 🛠️ Tools and Technologies

| Tool | Purpose |
|---|---|
| Microsoft Excel | Data cleaning, calculations, analysis and dashboards |
| SQL | Database querying and data analysis |
| Python | Data manipulation and exploratory data analysis |
| Git | Version control |
| GitHub | Project documentation and portfolio management |

*SQL and Python components will be added as the project develops.*

---

## 📁 Repository Structure

```text
retail-sales-data-analysis/
│
├── README.md
│
├── data/
│   ├── raw/
│   │   └── retail_sales.csv
│   │
│   └── processed/
│       └── cleaned_sales.csv
│
├── excel/
│   └── retail_sales_analysis.xlsx
│
├── sql/
│   └── sales_analysis.sql
│
├── python/
│   └── sales_analysis.ipynb
│
├── visualizations/
│   ├── monthly_revenue.png
│   ├── product_performance.png
│   └── regional_performance.png
│
└── reports/
    └── business_findings.md
```

---

## 📊 Dataset Description

The dataset contains retail transaction records with the following fields:

| Column | Description |
|---|---|
| Transaction_ID | Unique transaction identifier |
| Date | Date of the transaction |
| Product | Product purchased |
| Category | Product category |
| Region | Geographical sales region |
| Quantity | Number of units purchased |
| Unit_Price | Price per individual unit |

**Dataset type:** Fictional retail transaction data.

---

## 🧹 Data Cleaning and Preparation

The following data-quality issues were identified and addressed:

1. **Duplicate records:** Duplicate transaction 1014 was identified and removed.
2. **Missing quantity:** Transaction 1012 had a missing quantity and was excluded from the analysis.
3. **Missing unit price:** Transaction 1015 had a missing unit price. A value of R250 was used based on another transaction for the same product. This is an assumption and should be verified against the original transaction records.
4. **Data formatting:** Relevant columns were formatted to improve consistency and readability.

Data-cleaning decisions were documented separately to maintain transparency.

---

## 📈 Key Findings

Based on the cleaned dataset:

| Metric | Result |
|---|---:|
| Total Revenue | R72,290 |
| Total Units Sold | 62 |
| Transactions Analysed | 14 |
| Average Revenue per Transaction | R5,163.57 |

### Product Performance

- Laptops generated the highest revenue at R37,500.
- T-Shirts recorded the highest sales volume, with 18 units sold.
- The results demonstrate that the product with the highest sales volume does not necessarily generate the highest revenue.

### Category Performance

- Electronics generated the highest category revenue at R44,100.
- Electronics contributed approximately 61% of total revenue.

### Regional Performance

- Gauteng generated the highest revenue at R39,840.
- KwaZulu-Natal generated R23,100.
- Western Cape generated R9,350.

### Monthly Performance

Revenue decreased across the three months analysed:

- January: R37,250
- February: R21,990
- March: R13,050

Further investigation would be required to determine the reasons behind this decline.

---

## 💡 Business Recommendations

Based on the initial analysis:

1. Investigate the strong revenue contribution from laptops and other electronics products.
2. Review regional sales performance to identify opportunities in lower-revenue regions.
3. Investigate the decline in monthly revenue before making operational changes.
4. Analyse product costs and profit margins before making investment decisions based on revenue alone.
5. Improve transaction data collection to minimise missing and inaccurate records.

---

## 📉 Visualisations

The Excel dashboard includes visualisations covering:

- Revenue by product.
- Revenue by category.
- Revenue by region.
- Monthly revenue performance.
- Units sold by product.

Additional visualisations will be added as the project develops.

---

## 🧠 Skills Demonstrated

- Data cleaning and preparation.
- Exploratory data analysis.
- Excel formulas and functions.
- Data aggregation and summarisation.
- Business intelligence and dashboard development.
- Data interpretation and communication.
- Git and GitHub version control.

---

## 🚀 Future Improvements

The project will be expanded through the following stages:

- [ ] Recreate the analysis using SQL.
- [ ] Perform exploratory data analysis using Python and Pandas.
- [ ] Develop additional statistical insights.
- [ ] Build an interactive Power BI dashboard.
- [ ] Compare findings across Excel, SQL and Python.
- [ ] Improve business recommendations using additional data.

---

## 👨‍💻 Author

**Buhle Sabisa**

Information Technology Student | Aspiring Data Analyst

- GitHub: [@Buhles57](https://github.com/Buhles57)
- LinkedIn: [Buhle Sabisa](https://www.linkedin.com/in/buhle-sabisa-520b85216/)

---

*This project forms part of my practical data analytics learning journey, with a focus on developing technical skills and transforming data into meaningful business insights.*
