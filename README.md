# FNP Sales Analysis Dashboard

This repository contains a comprehensive Sales Analysis Dashboard developed in MS Excel for Ferns N Petals (FNP), a leading gifting and occasions company. The dashboard provides actionable insights into sales performance, customer behavior, product trends, and delivery metrics to support strategic business decisions.

---

## Features

- **Dynamic Dashboard:** Interactive visualizations powered by Pivot Tables, Charts, and Slicers.
- **Key Metrics & KPIs:** Includes Total Orders, Total Revenue, Average Customer Spending, and Order-to-Delivery Time.
- **Sales Analysis:** Insights across months, occasions, hours of the day, top cities, and top products.
- **Data Preparation:** Cleaned and transformed raw datasets using Power Query.
- **Relational Modeling:** Established with Power Pivot to enable cross-table calculations.
- **Custom Measures:** DAX formulas used to compute critical metrics accurately.

---

## Technical Methodology

- **Power Query (Get & Transform Data):**  
  - Data ingestion, cleansing, transformation, and feature engineering.  
  - Calculated columns include Revenue, Days (Order-to-Delivery), Month Name, Day Name, and Hour of Order.

- **Power Pivot (Data Model):**  
  - Relational modeling linking Customers, Orders, and Products tables.  
  - Enables complex cross-table calculations.

- **DAX (Data Analysis Expressions):**  
  - Custom Measures for metrics like Total Revenue, Average Customer Spending, etc.

- **Pivot Tables & Charts:**  
  - Aggregates data from Power Pivot and visualizes trends.

- **Slicers:**  
  - Provides interactive filtering by Occasion and Date Range for deeper analysis.

---

## Key Metrics

| Metric                     | Value (Displayed) | Calculation Basis                        |
|-----------------------------|-----------------|------------------------------------------|
| Total Orders                | 47              | Count of all transactions                |
| Total Revenue               | ₹2,37,547.00    | Sum of Revenue column                     |
| Order-to-Delivery Time      | 5.40 days       | Average of Days column                     |
| Avg Customer Spending       | ₹5,054.19       | Total Revenue ÷ distinct customers count |

---

## Visualizations & Insights

| Chart Name               | Business Insight Addressed                                          |
|---------------------------|--------------------------------------------------------------------|
| Revenue by Months         | Identifies monthly sales trends and peak periods                   |
| Revenue by Occasions      | Compares revenue across occasions to highlight profitable events   |
| Top 10 Cities by Orders   | Shows high-volume geographic areas for targeted strategies         |
| Top 5 Products by Revenue | Highlights high-revenue products for inventory and promotions      |
| Revenue by Hour (Order)   | Analyzes ordering patterns to optimize support and advertising     |

---

## Purpose

This project demonstrates how **advanced MS Excel features** can be leveraged for **deep-dive sales analysis**. It provides FNP management with a professional, **data-driven tool** to optimize sales strategies, inventory planning, and customer satisfaction.

---

## Tools & Technologies

- Microsoft Excel
- Power Query (Get & Transform Data)
- Power Pivot (Data Model)
- DAX (Data Analysis Expressions)
- Pivot Tables, Charts & Slicers

---

## Conclusion

The FNP Sales Analysis Dashboard successfully integrates data preparation, modeling, and visualization in Excel to provide actionable insights. It serves as a practical example of applying business intelligence tools to real-world sales data.
