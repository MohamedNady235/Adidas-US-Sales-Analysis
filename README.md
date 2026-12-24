# Adidas US Sales Analysis

An end-to-end data analytics and machine learning project focused on analyzing Adidas US sales data using Python, PySpark, Spark SQL, and Machine Learning.

## Project Overview

This project explores Adidas sales performance across the United States through data cleaning, processing, analysis, and predictive modeling.

The main objective is to extract meaningful business insights, identify sales trends, analyze product and regional performance, and evaluate machine learning models for predicting operating profit.

## Technologies Used

- **Python** – Data processing and analysis.
- **PySpark** – Distributed data processing.
- **Spark RDD** – Low-level distributed data operations.
- **Spark DataFrame** – Structured data processing.
- **Spark SQL** – SQL-based analytical queries.
- **Machine Learning** – Predictive modeling using Spark MLlib.
- **Pandas & Excel** – Data inspection and reporting.

## Project Structure

```text
Adidas-US-Sales-Analysis/
│
├── Dataset/
│   ├── Adidas US Sales Datasets..xlsx
│   ├── adidas_clean.csv
│   ├── adidas_clean.xlsx
│   └── adidas_model_results_updated.xlsx
│
├── Notebooks/
│   ├── clean_adidas.ipynb
│   ├── rdd_project.ipynb
│   ├── Dataframe.ipynb
│   ├── spark_sql.ipynb
│   └── Adidas_Machine_Learning.ipynb
│
├── Reports/
│   └── Adidas_US_Sales_Project_Report_Updated.docx
│
└── README.md
```

## Project Workflow

### 1. Data Cleaning and Preprocessing
- Loaded and inspected the original dataset.
- Handled invalid records and checked missing values.
- Identified duplicate records and potential outliers.
- Prepared cleaned datasets for further analysis.

### 2. RDD Analysis
- Applied Spark RDD transformations and actions.
- Analyzed sales distribution by sales method.
- Identified top-performing state and city combinations.

### 3. DataFrame Analysis
- Used PySpark DataFrames for structured data processing.
- Performed aggregations and statistical analysis.
- Explored sales and operating profit metrics.

### 4. Spark SQL Analysis
- Executed analytical SQL queries.
- Analyzed sales by region, retailer, product, and sales method.
- Explored yearly and quarterly trends.
- Applied window functions and ranking operations.

### 5. Machine Learning
Developed and evaluated predictive models using Spark MLlib.

The models include:
- Random Forest Regressor
- Gradient-Boosted Tree Regressor
- Decision Tree Regressor
- Linear Regression

The target variable is **Operating Profit**.

## Machine Learning Results

| Model | RMSE | MAE | R² |
|---|---:|---:|---:|
| Gradient-Boosted Tree | 8,604.48 | 3,800.19 | 0.9766 |
| Random Forest | 9,887.99 | 4,260.97 | 0.9691 |
| Decision Tree | 12,160.54 | 4,994.34 | 0.9533 |
| Linear Regression | 16,908.51 | 9,597.11 | 0.9098 |

**Best-performing model:** Gradient-Boosted Tree Regressor, based on the reported evaluation metrics.

All four models are trained in `Notebooks/Adidas_Machine_Learning.ipynb` on the same 80/20 train-test split (seed 42), so the table above is reproduced by running the notebook.

## Key Findings

- Total sales reached approximately **$899.9 million**.
- The cleaned dataset contains **9,644 records** and **20 columns**.
- Online sales represented the largest sales-method category by transaction count.
- Gradient-Boosted Trees achieved the best overall predictive performance among the evaluated models.
- Feature importance analysis highlighted `price_x_units`, `units_sold`, and `sales_x10_flag` as influential features.

**Model interpretation note:** Some sales-related features are strongly associated with operating profit. This relationship should be considered when interpreting model performance and feature importance.

## Repository Contents

- **Dataset:** Original and processed datasets, plus model results.
- **Notebooks:** Complete project implementation and analysis.
- **Reports:** Detailed project documentation in PDF and Word formats.

## Project Goal

To demonstrate practical skills in data engineering, big data processing, exploratory data analysis, SQL analytics, and machine learning using a real-world retail sales dataset.

---

**Project:** Adidas US Sales Analysis  
**Tools:** Python | PySpark | Spark SQL | Machine Learning
