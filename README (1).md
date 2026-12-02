# Customer Shopping Behavior Analysis

## Overview

An end-to-end data analytics project focused on understanding customer shopping behavior, spending patterns, product preferences, and customer loyalty. The project transforms raw transactional data into actionable business insights using Python, MySQL, and Tableau to support data-driven decision-making.

## Dataset

- **Dataset:** `customer_data.csv`
- **Records:** 3,900
- **Original columns:** 18
- **Key attributes:** Customer demographics, purchase amount, product category, review ratings, subscription status, purchase frequency, discounts, and shipping type.

## Tools and Technologies

| Tool | Purpose |
| --- | --- |
| Python (Pandas) | Exploratory data analysis, cleaning, and feature engineering |
| Jupyter Notebook | Data exploration and preprocessing |
| SQLAlchemy and PyMySQL | Python-to-MySQL database integration |
| MySQL Server | SQL queries and business analysis |
| Tableau | Interactive dashboard and KPI visualization |
| Gamma | Presentation of key findings |
| PDF report | Project documentation and business recommendations |

## Project Steps

1. **Data loading and EDA:** Imported the CSV using Pandas, examined data types and summary statistics, and checked missing values and duplicates.
2. **Data cleaning:** Filled 37 missing review ratings using category-wise medians, standardized column names, and removed the redundant promo code column.
3. **Feature engineering:** Created age groups and converted purchase frequency into days.
4. **Database integration:** Loaded the cleaned dataset into MySQL using SQLAlchemy and PyMySQL.
5. **SQL analysis:** Analyzed revenue by demographics, customer segments, product performance, discounts, shipping preferences, and subscription behavior.
6. **Dashboard development:** Built an interactive Tableau dashboard with KPIs, charts, and filters.
7. **Reporting and presentation:** Documented findings and business recommendations in a PDF report and created a presentation using Gamma.

## Dashboard

The interactive Tableau dashboard presents:

- Total customers, average purchase amount, and average review rating.
- Subscription status distribution.
- Revenue and sales by product category and age group.
- Filters for gender, subscription status, product category, and shipping type.

[View the interactive Tableau Public dashboard](https://public.tableau.com/app/profile/raksha.agrawal6718/viz/Book2_17962432018640/Dashboard1)

## Results and Key Insights

| KPI | Value |
| --- | ---: |
| Total customers | 3,900 |
| Total purchase revenue | $233,081 |
| Average purchase amount | $59.76 |
| Average review rating | 3.75/5 |
| Subscription rate | 27% |

- Clothing generated the highest revenue among product categories.
- Young adults contributed the highest revenue among age groups.
- 839 customers used discounts while spending above the overall average purchase amount.
- Express shipping customers had a higher average purchase amount than standard shipping customers.
- Gloves had the highest average product rating.

## Business Recommendations

- Encourage subscriptions through exclusive benefits.
- Strengthen customer loyalty programs to encourage repeat purchases.
- Review discount strategies to balance sales and profitability.
- Promote top-rated and best-selling products.
- Develop targeted marketing campaigns for high-revenue customer segments.

## How to Run

1. Clone or download this repository from GitHub.
2. Install the required Python libraries:

   ```bash
   pip install pandas sqlalchemy pymysql openpyxl notebook
   ```

3. Start MySQL Server and create the database:

   ```sql
   CREATE DATABASE IF NOT EXISTS customer_behaviour;
   ```

4. Open `Customer_shopping_behavior_analysis.ipynb` in Jupyter Notebook and keep `customer_data.csv` in the same folder.
5. Configure the MySQL connection with your local database credentials and run the notebook cells. The notebook loads the cleaned data into the `customer` table. Note that rerunning the database export replaces this table.
6. Run the business analysis queries in MySQL Workbench using the project report as a guide.
7. Explore the dashboard using the Tableau Public link above, or open the Tableau workbook locally if included in the repository.
8. Refer to the PDF report and PowerPoint presentation for detailed findings and recommendations.

## Conclusion

This project demonstrates a complete data analytics workflow, from data preparation and SQL analysis to interactive visualization and business reporting. It illustrates how customer transaction data can inform marketing, customer retention, and sales strategies.
