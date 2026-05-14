# Sales Data Dashboard - Power BI

## Overview

This project is an interactive sales analytics dashboard developed using Power BI. The dashboard provides insights into sales performance, customer trends, product quantity analysis, payment modes, and city-wise sales distribution.

The data cleaning and transformation process was performed using Power Query in Excel before creating the dashboard in Power BI.

---

# Dataset Columns

The dataset contains the following headers:

| Column Name  |
| ------------ |
| Order ID     |
| Product      |
| Quantity     |
| Price        |
| Sale Date    |
| City         |
| Salesperson  |
| Payment Mode |
| Discount     |
| Total Sales  |

---

# Dynamic Worksheet Handling

The project is designed to automatically detect and process worksheets whose names start with:

```text
sales_
```

Only worksheets following this naming pattern are included in the transformation process.

The system can automatically:

- Append data from multiple worksheets into a single consolidated dataset
- Handle worksheets with blank top rows
- Detect and promote headers even when headers are not present in the first row
- Ignore unrelated worksheets in the workbook
- Dynamically update appended data when new worksheets are added

---

# Data Cleaning & Transformation

The following data cleaning operations were performed using Power Query:

- Converted Payment Mode text values into standardized formats
- Converted Discount column into numeric values
- Replaced blank/null values with "Unknown"
- Removed inconsistencies in text data
- Ensured proper data types for dates and numeric columns
- Created dynamic transformations for automatic updates

---

# Automated Features

## Dynamic Total Sales Calculation

The project automatically creates the Total Sales column using calculations, so manually adding the Total Sales column in the worksheet is not necessary.

Formula logic:

```text
Total Sales = (Quantity × Price)
```

---

# Dashboard Features

- KPI Cards

  - Total Sales
  - Top Salesperson
  - Top Payment Mode

- Interactive Slicers

  - City-wise filtering

- Visualizations

  - Top 5 Customers
  - Quantity by Product
  - Sales by Payment Mode
  - City-wise Sales Map

- Dynamic and interactive dashboard design

---

# Tools & Technologies Used

- Excel
- Power Query in Excel
- DAX
- Power BI (Dashboard & Visualization)



# Project Workflow

1. Data Collection
2. Data Cleaning using Power Query
3. Data Transformation
4. DAX Measure Creation
5. Dashboard Design
6. Interactive Visualization Development

---

# Dashboard Preview

```markdown
![Dashboard](Sales_dashboard.png)
```

---

# Future Improvements

- Add monthly sales trend analysis
- Add profit margin analysis
- Add forecasting visuals
- Add dynamic KPI comparisons with previous month

---

# Author

Karan Singh

