# Brazilian-E-Commerce-Data-Analysis

An end-to-end exploratory data analysis project using the **Olist Brazilian E-Commerce dataset** (9 relational tables). In this project, I explored the raw data, cleaned and prepared it for analysis, answered **40+ business questions**, and visualised the trends using Python.

*(For detailed findings, metrics, and business recommendations, please refer to the final PDF report in this repository.)*

## Dataset Used
**Olist Brazilian E-Commerce Dataset** covering 9 tables:
- `customers`, `geolocation`, `order_items`, `payments`, `reviews`, `orders`, `products`, `sellers`, and `product_category_translations`.

## Tools & Libraries
- **Language:** Python
- **Libraries:** Pandas, NumPy, Matplotlib, Seaborn
- **Environment:** Jupyter Notebooks

## What I Did (Project Workflow)
1. **Data Understanding:** Loaded and explored all 9 tables to inspect schemas, data types, relationships, and missing values.
2. **Data Cleaning & Preparation:**
   - Removed duplicate records from the `geolocation` table.
   - Converted timestamp columns to proper `datetime` format.
   - Dropped unnecessary review comment columns (`title` and `message`).
   - Handled missing values using mode and mean imputation where needed.
   - Exported cleaned CSV files for analysis.
3. **Exploratory Data Analysis (EDA):** Wrote queries and aggregations to solve **40+ analytical questions** across order performance, product categories, customer behaviour, payments, delivery logistics, and customer satisfaction.
4. **Data Visualisation:** Built charts and plots using Matplotlib and Seaborn to highlight trends, distributions, and category-level comparisons.
5. **Reporting:** Compiled all insights, limitations, and recommendations into a final PDF report.
