# 📦 Supply Chain & E-commerce Delivery Performance Analysis

## 📌 Project Overview
This project explores e-commerce supply chain data to understand delivery performance, identify potential operational bottlenecks, and analyse how delivery delays relate to order profitability.

The analysis uses the **DataCo Supply Chain Dataset** and focuses on turning raw operational data into meaningful business insights.

## 🎯 Objectives
- Analyse overall delivery performance.
- Identify patterns in late, early, and on-time deliveries.
- Compare delivery performance across shipping modes and regions.
- Explore order profitability across different delay categories.
- Highlight potential areas for operational improvement.

## 🛠️ Tools & Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## 🔍 Project Workflow

1. **Data Cleaning:** Handled missing values, selected relevant columns, and excluded cancelled orders.
2. **Feature Engineering:** Calculated delivery delays by comparing actual processing time with scheduled shipment days.
3. **Exploratory Data Analysis:** Analysed delivery patterns and order distribution.
4. **Operational Analysis:** Compared delivery performance across shipping modes, regions, customer segments, and departments.
5. **Profitability Analysis:** Examined order profitability across different delivery-delay categories.
6. **Visualization:** Created charts to communicate findings and highlight trends.

## 📊 Key Findings

- Analysed **3,921 orders** after cleaning and excluding cancelled orders.
- **54.65% of orders** were delivered later than their scheduled shipment duration.
- One-day delays were the most frequently observed delay category.
- Shipping modes showed noticeable differences in delivery performance.
- Profitability analysis identified 3,151 profitable orders, 747 loss-making orders, and 23 break-even orders.

## 💡 Business Insights

The analysis highlights delivery delays as an important operational challenge. Shipping modes and regional patterns provide useful starting points for investigating potential bottlenecks.

It also explores the relationship between delivery delays and recorded order profitability, helping identify areas that may need further business investigation.

## 📁 Project Structure

```text
Supply-Chain-Analysis/
│
├── Supply_Chain_Analysis.ipynb
├── README.md
└── dataset/
    └── DataCoSupplyChainDataset.csv
```

## 🚀 Conclusion

This project demonstrates how exploratory data analysis can help businesses understand supply chain performance, identify patterns in delivery delays, and make more informed operational decisions.

**Note:** The findings are descriptive and highlight areas for further investigation; they do not establish the root causes of delivery delays.

---

*Created as a Data Analytics project using Python and exploratory data analysis.*
