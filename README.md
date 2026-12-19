
# Data Science - Week 1 Assignment

### Project Overview

This project is completed as part of the **Data Science – Week 1 Assignment**.

The main objective of this assignment is to develop practical skills in data cleaning, exploratory data analysis, business KPI calculation, data visualization, and analytical reporting using Python.

The project uses the **Sample Superstore Sales Dataset** to perform data preprocessing, analyze sales performance, identify customer behavior patterns, and create a sales analytics dashboard.

---

## Objectives

- Understand and inspect a real-world sales dataset.
- Identify and handle missing values and duplicate records.
- Perform data validation and standardization.
- Calculate important business performance KPIs.
- Analyze sales trends and customer purchasing behavior.
- Create meaningful data visualizations.
- Develop a consolidated sales analytics dashboard.
- Communicate findings through a structured report.

---

## Dataset Description

**Dataset Name:** Sample Superstore Sales Dataset

**Dataset Source:** Kaggle

**Dataset Link:** https://www.kaggle.com/datasets/vivek468/superstore-dataset-final

The dataset contains historical retail sales information, including order details, customer information, product categories, sales, profits, discounts, and geographical details.

### Important Dataset Features

| Column | Description |
|---|---|
| Order ID | Unique order identifier |
| Order Date | Date of customer order |
| Customer ID | Customer identifier |
| Customer Name | Name of customer |
| Segment | Customer segment |
| Product Name | Name of product |
| Category | Product category |
| Sub-Category | Product subcategory |
| Sales | Sales amount |
| Quantity | Number of units sold |
| Discount | Discount applied |
| Profit | Profit generated |
| Region | Sales region |
| City | Customer city |
| Ship Mode | Shipping method |

---

## Technologies and Tools Used

- **Python:** Primary programming language.
- **VS Code:** Development environment.
- **Jupyter Notebook:** Interactive coding and analysis.
- **Pandas:** Data manipulation and cleaning.
- **NumPy:** Numerical operations.
- **Matplotlib:** Data visualization.
- **Seaborn:** Statistical visualization.
- **Git & GitHub:** Version control and project submission.

---

## Tasks Performed

### Task 1: E-Commerce Dataset Cleaning

The dataset was inspected and processed to improve data quality and consistency.

Activities performed:

- Loaded and inspected the raw dataset.
- Examined rows, columns, and data types.
- Identified missing values.
- Calculated missing-value percentages.
- Checked and handled duplicate records.
- Validated numerical and date columns.
- Standardized categorical values.
- Saved the cleaned dataset separately.

**Output:** Cleaned Superstore CSV dataset.

### Task 2: Sales Data Analysis

Performed exploratory data analysis to understand business performance and customer purchasing patterns.

#### Key Performance Indicators (KPIs)

1. Total Revenue
2. Total Orders
3. Average Order Value
4. Total Units Sold
5. Top-Selling Category
6. Top Revenue-Generating Product

#### Additional Analysis

- Monthly sales trend analysis.
- Category-wise revenue analysis.
- Product performance analysis.
- Customer purchasing behavior.
- Repeat customer analysis.
- Region-wise sales performance.
- Customer segment analysis.

**Output:** KPI summary and business observations.

### Task 3: Data Visualization Challenge

Created different visualizations to communicate important business insights.

#### Visualizations Created

- Bar Chart: Revenue by Product Category.
- Line Chart: Monthly Sales Trend.
- Pie Chart: Sales Contribution by Category.
- Dashboard Mockup: Superstore Sales Analytics Dashboard.

The dashboard combines KPI cards and multiple charts to provide an overview of sales performance.

### Dashboard Preview

![Superstore Sales Dashboard](Data-Science-Week1-Assignment/outputs/dashboard/dashboard_mockup.png)

---

## Project Folder Structure

```text
Data-Science-Week1-Assignment/
│
├── data/
│   ├── raw/
│   │   └── Sample_Superstore.csv
│   │
│   └── cleaned/
│       └── cleaned_superstore.csv
│
├── notebooks/
│   └── week1_analysis.ipynb
│
├── outputs/
│   ├── charts/
│   │   ├── revenue_by_category.png
│   │   ├── monthly_sales_trend.png
│   │   └── category_sales_pie.png
│   │
│   └── dashboard/
│       └── dashboard_mockup.png
│
├── reports/
│   └── final_report.pdf
│
├── README.md
│
└── requirements.txt
```

---

## Installation and Setup

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Navigate to the Project Directory

```bash
cd Data-Science-Week1-Assignment
```

### 3. Create a Virtual Environment

```bash
python -m venv .venv
```

### 4. Activate the Virtual Environment

For Windows:

```bash
.venv\Scripts\activate
```

### 5. Install Required Libraries

```bash
pip install -r requirements.txt
```

### 6. Run the Jupyter Notebook

Open the project in VS Code and launch:

```text
notebooks/week1_analysis.ipynb
```

Select the virtual environment as the notebook kernel and execute the cells sequentially.

---

## Requirements

The following Python libraries are required:

```text
pandas
numpy
matplotlib
seaborn
jupyter
openpyxl
```

---

## Expected Project Outputs

The project produces the following outputs:

- Raw dataset inspection summary.
- Missing-value analysis.
- Duplicate detection and validation results.
- Cleaned dataset.
- Sales KPI summary.
- Customer and regional analysis.
- Monthly sales trend visualization.
- Category-wise sales visualization.
- Customer segment visualization.
- Sales analytics dashboard.
- Final analytical report.

---

## Key Learning Outcomes

Through this assignment, I gained practical experience in:

- Data preprocessing and cleaning using Pandas.
- Handling missing and duplicate records.
- Performing exploratory data analysis (EDA).
- Calculating business KPIs.
- Identifying sales and customer trends.
- Creating professional data visualizations.
- Building a dashboard using Python.
- Organizing and documenting a data science project.
- Managing project files using Git and GitHub.

---

## Conclusion

This project demonstrates an end-to-end data analytics workflow, starting from raw dataset inspection and data cleaning to sales analysis, visualization, and dashboard creation.

The analysis helps understand business performance, identify sales patterns, and explore customer purchasing behavior through data-driven insights.

---

## Author

**Name:** Diya Mokal

**Assignment:** Week 1

**Tools:** Python, Pandas, NumPy, Matplotlib, Seaborn, VS Code, Jupyter Notebook
