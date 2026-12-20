# Retail Sales Analysis

## Project Overview

This project focuses on analyzing retail sales data using Python, Pandas, NumPy, Matplotlib, Seaborn, and SQLite.

The objective is to clean and analyze retail sales data, identify sales trends, explore category and regional performance, and extract meaningful business insights.

## Tools & Technologies

- Python 3.13
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SQLite
- SQL

## Project Structure

```text
Retail-Sales-Analysis/
│
├── retail_sales.csv
├── cleaned_dataset.csv
├── retail.db
│
├── charts/
│   ├── category_sales.png
│   ├── region_sales.png
│   ├── monthly_sales.png
│   ├── payment_counts.png
│   └── product_sales.png
│
├── Retail.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

## Project Workflow

1. Loaded and inspected the retail sales dataset.
2. Identified and handled missing values.
3. Cleaned and prepared the dataset using Pandas.
4. Performed Exploratory Data Analysis (EDA).
5. Created visualizations to understand sales patterns.
6. Loaded cleaned data into an SQLite database.
7. Performed SQL queries to analyze business performance.
8. Extracted five key business insights.

## Visualizations

### 1. Category-wise Sales

![Category Sales](charts/category_sales.png)

### 2. Region-wise Sales

![Region Sales](charts/region_sales.png)

### 3. Monthly Sales Trend

![Monthly Sales](charts/monthly_sales.png)

### 4. Payment Status Analysis

![Payment Counts](charts/payment_counts.png)

### 5. Product-wise Sales

![Product Sales](charts/product_sales.png)

## Key Business Insights

### 1. Category Performance

- Highest Revenue Category: Electronics
- Total Revenue: ₹3,113,768.00
- Lowest Revenue Category: Home & Kitchen
- Total Revenue: ₹1,012,809.00

**Insight:** Electronics generated the highest revenue among all product categories, while Home & Kitchen generated the lowest.

### 2. Regional Sales Performance

- Highest Performing Region: East
- Total Sales: ₹2,605,903.00
- Lowest Performing Region: Central
- Total Sales: ₹1,740,295.00

**Insight:** The East region recorded the highest sales, whereas Central recorded the lowest sales.

### 3. Monthly Sales Trends

- Highest Sales Month: September 2025
- Monthly Sales: ₹1,908,353.00
- Lowest Sales Month: May 2025
- Monthly Sales: ₹340,992.00

**Insight:** September 2025 recorded the highest monthly sales, while May 2025 recorded the lowest.

### 4. Payment Status Analysis

- Most Frequent Status: Refunded
- Number of Orders: 122
- Least Frequent Status: Failed
- Number of Orders: 86

**Insight:** Refunded was the most frequent payment status, indicating an opportunity to investigate refund patterns and understand their causes.

### 5. Product Performance

- Highest Revenue Product: Laptop
- Total Revenue: ₹1,036,248.00
- Lowest Revenue Product: Cookware Set
- Total Revenue: ₹137,121.00

**Insight:** Laptops generated the highest revenue among individual products, while Cookware Sets generated the lowest.

## How to Run

### 1. Clone the Repository

```bash
git clone https://github.com/harshcode42/Retail-Sales-Analysis.git
```

### 2. Navigate to the Project

```bash
cd Retail-Sales-Analysis
```

### 3. Create Virtual Environment

```bash
python -m venv .venv
```

### 4. Activate Virtual Environment

Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

### 5. Install Dependencies

```bash
pip install -r requirements.txt
```

### 6. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open `Retail.ipynb` and run the notebook cells.

## Author

Harshwardhan Suryavanshi

GitHub: https://github.com/harshcode42
