Financial Performance Dashboard

An interactive **Power BI dashboard** designed to analyze financial and business performance across sales, profit, products, segments, and countries.

📊 Dashboard Preview

![Financial Performance Dashboard](dashboard.png)

🚀 Project Overview

This dashboard transforms financial data into an interactive business intelligence report, helping users monitor key performance indicators and identify trends across different products, market segments, and countries.

🔍 Key Insights & Analysis

The dashboard includes:

* **Total Sales**
* **Total Profit**
* **Total Units Sold**
* **Profit Margin**
* Monthly Sales Trend
* Sales by Product
* Sales by Segment
* Sales vs Profit Trend
* Profit by Country
* Sales Target Achievement
* Country Performance Overview

📈 Visualizations Used

This project demonstrates a variety of Power BI visualizations:

* KPI Cards
* Line Chart
* Donut Chart
* Treemap
* Line and Clustered Column Chart
* Waterfall Chart
* Gauge
* Matrix

🛠️ Tools & Technologies

* **Power BI Desktop**
* **DAX**
* **Power Query**
* **CSV Dataset**

📐 Key DAX Measures

### Total Sales

```DAX
TotalSales =
SUM('financial-data'[Sales])
```

### Total Profit

```DAX
TotalProfit =
SUM('financial-data'[Profit])
```

### Total Units Sold

```DAX
TotalUnitsSold =
SUM('financial-data'[Units Sold])
```

### Profit Margin

```DAX
ProfitMargin =
DIVIDE([TotalProfit], [TotalSales], 0)
```

### Sales Target

```DAX
SalesTarget =
[TotalSales] * 1.10
```

### Sales Achievement

```DAX
SalesAchievement =
DIVIDE([TotalSales], [SalesTarget], 0)
```

📁 Repository Structure

```text
Financial-Performance-Dashboard/
│
├── Financial_Performance_Dashboard.pbix
├── financial-data.csv
├── dashboard.png
└── README.md
```

🎯 Skills Demonstrated

* Data Analysis
* Financial Performance Analysis
* Data Visualization
* DAX Calculations
* KPI Development
* Interactive Dashboard Design
* Business Intelligence Reporting

👤 Author

**Maham Zaka**

Aspiring Data Analyst | Power BI | SQL | Excel | Python
