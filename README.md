# Sales-Business-Performance-Analysis
# Sales & Business Performance Analysis

An end-to-end Data Analytics project focused on analyzing sales, profitability, customer behavior, and business performance using **Python, SQL (PostgreSQL), and Power BI**.

## 1. Project Overview

The objective of this project is to analyze business sales data, identify important trends, evaluate profitability, and generate actionable business insights.

The project follows an end-to-end data analytics workflow, starting with data loading and cleaning in Python, followed by Exploratory Data Analysis (EDA), SQL-based business analysis, and interactive dashboard development in Power BI.

## 2. Dataset

- **Dataset:** Sample Superstore Dataset
- **Records:** 9,994
- **Columns:** 21 original columns
- **Domain:** Retail / Sales Analytics

The dataset includes information about:
- Orders and shipping dates
- Customers and customer segments
- Product categories and sub-categories
- Sales, quantity, discounts, and profit
- Regions, states, and cities

## 3. Tools & Technologies

| Tool | Purpose |
|---|---|
| Python | Data analysis and cleaning |
| Pandas & NumPy | Data manipulation |
| Matplotlib & Seaborn | Data visualization |
| Jupyter Notebook | EDA and analysis |
| PostgreSQL | SQL-based business analysis |
| Power BI Desktop | Interactive dashboard |
| Git & GitHub | Project version control |

## 4. Project Workflow

### Phase 1: Data Loading & Understanding
- Imported the dataset into Python.
- Examined rows, columns, data types, and data structure.
- Used descriptive statistics to understand the data.

### Phase 2: Data Cleaning
- Checked missing values and duplicate records.
- Investigated data types and inconsistent values.
- Analyzed outliers without automatically removing valid business transactions.
- Prepared a cleaned dataset for further analysis.

### Phase 3: Exploratory Data Analysis (EDA)
Performed:
- Univariate Analysis
- Bivariate Analysis
- Multivariate Analysis
- Correlation Analysis
- Descriptive Statistics
- Time-Series Analysis

### Phase 4: SQL Business Analysis

Used PostgreSQL to answer business questions involving:
- Total revenue, profit, orders, and customers.
- Top-performing product categories.
- Top 10 customers by revenue.
- Regional sales and profitability.
- Loss-making sub-categories and products.
- Monthly revenue and profit trends.
- Discount and profitability analysis.
- Product ranking using Window Functions.
- Year-over-Year (YoY) revenue growth.

### Phase 5: Power BI Dashboard

Developed an interactive dashboard to monitor key business performance indicators.

**Key Performance Indicators (KPIs):**
- Total Sales
- Total Profit
- Total Orders
- Total Customers
- Profit Margin

**Dashboard Visualizations:**
- Sales by Product Category
- Profit by Region
- Sales by Region
- Sales and Profit by State
- Top Products by Sales
- Sales Trends by Year
- Category-wise Sales Distribution

**Interactive Filters:**
- Year
- Region
- Segment
- Ship Mode
- Month

## 5. Key Business Results

Based on the complete dataset:

| Business Metric | Result |
|---|---:|
| Total Sales | $2,297,200.86 |
| Total Profit | $286,397 |
| Total Orders | 9,994 |
| Total Customers | 793 |
| Profit Margin | 12.47% |

### Key Insights

- Technology generated the highest category-level profit.
- Furniture had comparatively lower profitability.
- Tables and Bookcases were among the loss-making sub-categories.
- Higher discount levels were associated with lower profitability.
- The West region generated the highest regional profit.

## 6. Repository Structure

```text
Sales-Business-Performance-Analysis/
│
├── Python-EDA/
│   └── sales.ipynb
│
├── SQL-Analysis/
│   └── query.sql
│
├── Dataset/
│   └── Sales_Business_Performance_Cleaned.csv
│
├── PowerBI-Dashboard/
│   ├── Sales_Business_Performance.pbix
│   └── dashboard-screenshot.png
│
├── Presentation/
│   └── project-presentation.pdf
│
└── README.md
```

## 7. How to Run the Project

### Python Analysis
1. Clone or download this repository.
2. Install the required Python libraries.
3. Open `sales.ipynb` using Jupyter Notebook.
4. Load the dataset from the Dataset folder.
5. Execute the notebook cells.

Install dependencies:

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

### SQL Analysis
1. Install PostgreSQL.
2. Create a database.
3. Import the cleaned dataset into PostgreSQL.
4. Update the table name in the SQL queries if required.
5. Execute the queries from `query.sql`.

### Power BI Dashboard
1. Install Power BI Desktop.
2. Open `Sales_Business_Performance.pbix`.
3. Update the dataset source path if required.
4. Refresh the data to explore the dashboard.

## 8. Project Deliverables

- Python EDA Notebook
- Cleaned Dataset
- PostgreSQL SQL Queries
- Interactive Power BI Dashboard
- Project Presentation (Gamma)

## 9. Business Value

This project demonstrates how raw business data can be transformed into meaningful insights using data analytics techniques.

It helps identify sales trends, evaluate product and regional profitability, understand customer performance, and support data-driven business decisions.

## 10. Author

**Faishal Raza**

Data Analyst | Python | SQL | Power BI | Excel

---

*If you find this project useful, feel free to explore the repository and share your feedback.*
