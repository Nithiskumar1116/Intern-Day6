Step 1: Create the Table

We start by creating a table named online_sales to store order information. 

The table includes:

order_id → Unique identifier for each order (Primary Key).

order_date → Date when the order was placed.

amount → Total amount of the order.

product_id → Identifier for the product sold.


Step 2: Insert Sample Data

Next, we insert sample sales records into the table. Each row represents a single order with details about when it was placed, the amount, and the product.
This data is required for testing queries and ensuring the analysis works correctly.


Step 3: Monthly Revenue and Order Volume

The first query groups sales data by year and month to calculate:

Total revenue (SUM(amount))

Order volume (COUNT(DISTINCT order_id))


Step 4: Filter by a Specific Year

We extend the analysis by filtering sales for a particular year (e.g., 2024). This helps in focusing only on the performance within a chosen year.


Step 5: Identify Top 5 Months by Revenue

Another query sorts months by total revenue and selects the top 5 performing months.
This helps in identifying seasonal peaks and periods of high sales performance.


Step 6: Product-Level Analysis

Finally, we calculate monthly revenue and order volume per product.
This breakdown allows us to see which products contribute most to revenue and how they perform across different months.