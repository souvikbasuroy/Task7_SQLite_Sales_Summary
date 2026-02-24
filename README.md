# Task 7 – Basic Sales Summary using SQLite and Python

## Objective
Used SQL inside Python to calculate total quantity sold and total revenue.

## Tools Used
- Python
- SQLite
- Pandas
- Matplotlib
- Jupyter Notebook

## SQL Query Used
SELECT product,
       SUM(quantity) AS total_quantity,
       SUM(quantity * price) AS revenue
FROM sales
GROUP BY product;

## Output
- Displayed sales summary table
- Created bar chart showing revenue by product

## Conclusion
This task demonstrates how SQL can be used inside Python for data analysis and visualization.
