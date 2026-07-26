# DATE-FUNCTIONS-in-SQL

To better understand sales trends over time, I used SQL date functions to extract different time components from the transaction date. This allowed me to analyze sales performance by year, month, month name, day, and day of the week.

The query also counts the number of unique customers and calculates the total revenue generated for each product category across different time periods. By grouping the data using these date attributes, I was able to identify seasonal trends, monthly performance, daily sales patterns, and customer purchasing behavior.

### Key SQL Functions Used

- **YEAR()** – Extracted the transaction year to analyze annual sales trends.
- **MONTH()** – Extracted the month number for monthly trend analysis.
- **MONTHNAME()** – Displayed month names for easier reporting and visualization.
- **DAY()** – Extracted the day of the month.
- **DAYNAME()** – Identified the day of the week to compare weekday and weekend sales.
- **COUNT(DISTINCT Customer ID)** – Measured the number of unique customers.
- **SUM(Total Amount)** – Calculated total revenue generated.
- **GROUP BY** – Aggregated the data across all non-aggregated columns to produce meaningful business summaries.

This analysis provided a time-based view of retail sales, helping uncover sales trends, customer activity patterns, and revenue performance that can support better business decision-making.
