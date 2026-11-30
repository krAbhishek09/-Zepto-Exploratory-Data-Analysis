# 🛒 Zepto Exploratory Data Analysis (EDA) | 🐍 Python Project

## 📌 Project Overview

This project focuses on Exploratory Data Analysis (EDA) of Zepto sales data to understand customer purchasing behaviour, product performance, sales trends, and delivery operations.

Using Python and its data science libraries, I performed data cleaning, data transformation, and data visualization to discover meaningful business insights and identify patterns in sales performance.

## 🛠️ Tech Stack

- 🐍 **Python** – Programming Language
- 🐼 **Pandas** – Data cleaning and manipulation
- 🔢 **NumPy** – Numerical operations
- 📊 **Matplotlib** – Data visualization
- 🎨 **Seaborn** – Statistical data visualization
- 📓 **Jupyter Notebook** – Development environment

## 📂 Dataset Description

The project uses two datasets:

### 📄 1. zepto_sales.csv

Contains sales transaction information:

- 🆔 order_id
- 📅 order_date
- 🌆 city
- 🚚 delivery_status
- 💰 total_amount
- ⏱️ delivery_time_mins
- 📦 quantity

### 📄 2. zepto_products.csv

Contains product-related information:

- 🛍️ product_name
- 🏷️ category
- 💵 base_price

## 🚀 Project Workflow

### 🧹 1. Data Cleaning and Preparation

Real-world datasets often contain errors and inconsistencies. The following steps were performed:

- 🔍 Identified and handled missing values.
- 🗑️ Removed 216 duplicate records.
- 🔄 Corrected data types and formatting.
- 📅 Converted order_date into datetime format.
- 📊 Used mean imputation for missing delivery_time_mins values.
- ✅ Prepared clean data for further analysis.

### 🔎 2. Exploratory Data Analysis (EDA)

**💰 Sales Analysis**
- Analyzed total sales and revenue.
- Identified top revenue-generating products.
- Examined monthly sales trends.
- Compared category-wise revenue.

**🛍️ Product Analysis**
- Identified high-performing products.
- Analyzed product categories.
- Compared product quantity and sales amounts.

**🌍 Geographical Analysis**
- Compared sales across different cities.
- Identified top revenue-generating cities.
- Analyzed city-wise business performance.

**🚚 Delivery Analysis**
- Calculated average delivery time.
- Compared delivery efficiency across cities.
- Examined delivery performance patterns.

### 📈 3. Data Visualization

Created different visualizations to understand sales and operational performance:

- 📊 Monthly Sales Trend Analysis
- 🏆 Top Products by Revenue
- 🥧 Category-wise Sales Distribution
- 🌆 City-wise Revenue Analysis
- ⏱️ Delivery Time Distribution
- 🔗 Quantity vs. Total Amount
- 🔥 Sales Correlation Heatmap
- 📅 City-wise and Monthly Sales Comparison
- 📉 Sales Distribution Analysis

## 💡 Key Business Insights

- 🏆 **Top Category:** Personal Care generated approximately 23.4M in sales.
- 🌆 **Top Performing Cities:** Mumbai and Bangalore recorded the highest sales.
- 🚚 **Delivery Efficiency:** Average delivery time was approximately 26 minutes across cities.
- 📅 **Highest Sales Month:** December 2024 recorded the highest monthly sales.
- 🛍️ **Top Products:** Handwash and Paneer 200g were among the high-revenue-generating products.

## 💻 How to Run This Project

Follow these steps to run the project on your local system.

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/krAbhishek09/-Zepto-Exploratory-Data-Analysis.git
```

### 2️⃣ Navigate to the Project Directory

```bash
cd -Zepto-Exploratory-Data-Analysis
```

### 3️⃣ Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

### 4️⃣ Open Jupyter Notebook

```bash
jupyter notebook
```

### 5️⃣ Run the Project

Open `zepto_Final_Project.ipynb` and run the notebook cells.

### 📁 Required Dataset Files

Make sure the following files are available in the project directory:

- `zepto_sales (2).csv`
- `zepto_products.csv`

## 🎯 Project Objectives

- 🐍 Improve Python programming and data analysis skills.
- 🧹 Understand real-world data cleaning techniques.
- 📊 Analyze customer purchasing behaviour.
- 📈 Identify sales trends and product performance.
- 💡 Generate meaningful business insights using data.

## 👨‍💻 Author

**Abhishek Kumar**

🎯 Aspiring Data Analyst

💻 Skills: Python | SQL | Excel | Pandas | NumPy | Data Visualization

🔗 **GitHub Profile:** https://github.com/krAbhishek09

---


