# Retail-Sales-Analysis

## Project Overview

This project analyzes retail sales data using Python, Pandas, Matplotlib, Seaborn and SQLite.

The objective is to clean the dataset, explore sales patterns, visualize business performance and extract meaningful business insights.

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

1. Load and inspect the retail dataset.
2. Identify and clean missing values.
3. Perform exploratory data analysis (EDA).
4. Create sales visualizations.
5. Load cleaned data into SQLite.
6. Execute SQL queries.
7. Extract five business insights.

## Visualizations

### 1. Category Sales

![Category Sales](charts/category_sales.png)

### 2. Region Sales

![Region Sales](charts/region_sales.png)

### 3. Monthly Sales

![Monthly Sales](charts/monthly_sales.png)

### 4. Payment Counts

![Payment Counts](charts/payment_counts.png)

### 5. Product Sales

![Product Sales](charts/product_sales.png)

## Business Insights

### 1. Category-wise Sales Performance

- Highest Revenue Category: Electronics
- Total Revenue: ₹3,113,768.00
- Lowest Revenue Category: Home & Kitchen
- Total Revenue: ₹1,012,809.00

**Finding:** Electronics generated the highest revenue, while Home & Kitchen generated the lowest revenue among the product categories.

### 2. Region-wise Sales Performance

- Highest Performing Region: East
- Total Sales: ₹2,605,903.00
- Lowest Performing Region: Central
- Total Sales: ₹1,740,295.00

**Finding:** The East region contributed the highest sales, whereas Central recorded the lowest sales.

### 3. Monthly Sales Trends

- Highest Sales Month: September 2025
- Total Sales: ₹1,908,353.00
- Lowest Sales Month: May 2025
- Total Sales: ₹340,992.00

**Finding:** September recorded the highest monthly sales, while May recorded the lowest.

### 4. Payment Status Analysis

- Most Frequent Payment Status: Refunded
- Number of Orders: 122
- Least Frequent Payment Status: Failed
- Number of Orders: 86

**Finding:** Refunded was the most frequent payment status. This deserves further investigation to understand refund patterns.

### 5. Product-wise Revenue Performance

- Highest Revenue Product: Laptop
- Total Revenue: ₹1,036,248.00
- Lowest Revenue Product: Cookware Set
- Total Revenue: ₹137,121.00

**Finding:** Laptops generated the highest product revenue, while Cookware Sets generated the lowest.

## How to Run the Project

### 1. Clone the repository

```bash
git clone https://github.com/harshcode42/Retail-Sales-Analysis
```

### 2. Navigate to the project

```bash
cd Retail-Sales-Analysis
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open `Retail.ipynb` and run the notebook cells.

## Author

Harshwardhan Suryavanshi
