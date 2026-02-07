# SQL Assessment - Answer Key

## Question 1: E-Commerce Order Analysis
**Time Allocation:** 35 minutes  
**Topics:** JOINS, CTEs, Subqueries, Aggregations

### Problem Statement
Find all customers who have placed orders in 2024, show their total order count, total amount spent, and the average order value. Only include customers who have spent more than $500 total. Also show the category they've spent the most money in. Order results by total amount spent descending.

### Correct SQL Solution

```sql
WITH customer_orders AS (
    -- Get customer order totals
    SELECT 
        c.customer_id,
        c.customer_name,
        c.email,
        COUNT(o.order_id) AS total_orders,
        SUM(o.total_amount) AS total_spent,
        AVG(o.total_amount) AS avg_order_value
    FROM customers c
    INNER JOIN orders o ON c.customer_id = o.customer_id
    WHERE strftime('%Y', o.order_date) = '2024'
    GROUP BY c.customer_id, c.customer_name, c.email
    HAVING SUM(o.total_amount) > 500
),
category_spending AS (
    -- Calculate spending by category for each customer
    SELECT 
        c.customer_id,
        p.category,
        SUM(oi.price * oi.quantity) AS category_total
    FROM customers c
    INNER JOIN orders o ON c.customer_id = o.customer_id
    INNER JOIN order_items oi ON o.order_id = oi.order_id
    INNER JOIN products p ON oi.product_id = p.product_id
    WHERE strftime('%Y', o.order_date) = '2024'
    GROUP BY c.customer_id, p.category
),
top_categories AS (
    -- Get the top spending category for each customer
    SELECT 
        customer_id,
        category AS top_category
    FROM (
        SELECT 
            customer_id,
            category,
            ROW_NUMBER() OVER (PARTITION BY customer_id ORDER BY category_total DESC) AS rn
        FROM category_spending
    ) ranked
    WHERE rn = 1
)
SELECT 
    co.customer_name,
    co.email,
    co.total_orders,
    co.total_spent,
    co.avg_order_value,
    tc.top_category
FROM customer_orders co
INNER JOIN top_categories tc ON co.customer_id = tc.customer_id
ORDER BY co.total_spent DESC;
```

### Key Concepts Tested
1. **CTEs (WITH clause)**: Breaking complex query into logical parts
2. **Multiple CTEs**: customer_orders, category_spending, top_categories
3. **INNER JOINs**: Combining customers, orders, order_items, products
4. **Aggregations**: SUM(), COUNT(), AVG() with GROUP BY
5. **HAVING clause**: Filtering aggregated results (> 500)
6. **Subquery**: Finding top category using ROW_NUMBER()
7. **Window Function**: ROW_NUMBER() OVER (PARTITION BY ... ORDER BY ...)
8. **Date filtering**: strftime('%Y', o.order_date) = '2024'

---

## Question 2: Employee Performance Ranking
**Time Allocation:** 25 minutes  
**Topics:** JOINS, Aggregations, Window Functions

### Problem Statement
For each department, show all employees with their total sales, department average sales, their rank within the department (by sales), and the difference between their sales and the department average. Only include employees with sales above $10,000. Order by department name, then by rank.

### Correct SQL Solution

```sql
WITH employee_sales AS (
    -- Calculate total sales per employee
    SELECT 
        e.employee_id,
        e.employee_name,
        d.department_id,
        d.department_name,
        SUM(s.sale_amount) AS total_sales
    FROM employees e
    INNER JOIN departments d ON e.department_id = d.department_id
    INNER JOIN sales s ON e.employee_id = s.employee_id
    GROUP BY e.employee_id, e.employee_name, d.department_id, d.department_name
    HAVING SUM(s.sale_amount) > 10000
)
SELECT 
    department_name,
    employee_name,
    total_sales,
    AVG(total_sales) OVER (PARTITION BY department_id) AS dept_avg_sales,
    RANK() OVER (PARTITION BY department_id ORDER BY total_sales DESC) AS rank_in_dept,
    total_sales - AVG(total_sales) OVER (PARTITION BY department_id) AS diff_from_avg
FROM employee_sales
ORDER BY department_name, rank_in_dept;
```

### Key Concepts Tested
1. **CTE**: Simplifying the query with employee_sales
2. **INNER JOINs**: employees → departments → sales
3. **Aggregation**: SUM() with GROUP BY
4. **HAVING clause**: Filtering for sales > 10000
5. **Window Functions**:
   - `AVG() OVER (PARTITION BY department_id)`: Department average
   - `RANK() OVER (PARTITION BY department_id ORDER BY total_sales DESC)`: Ranking within department
6. **Calculated field**: Difference from average (total_sales - dept_avg_sales)
7. **Multi-level ORDER BY**: department_name, then rank_in_dept

---

## Expected Output

### Question 1 Output
| customer_name  | email             | total_orders | total_spent | avg_order_value | top_category |
|----------------|-------------------|--------------|-------------|-----------------|--------------|
| John Smith     | john@email.com    | 5            | 1250.00     | 250.00          | Electronics  |
| Sarah Johnson  | sarah@email.com   | 3            | 780.00      | 260.00          | Clothing     |
| Mike Davis     | mike@email.com    | 4            | 650.00      | 162.50          | Electronics  |

### Question 2 Output
| department_name | employee_name | total_sales | dept_avg_sales | rank_in_dept | diff_from_avg |
|-----------------|---------------|-------------|----------------|--------------|---------------|
| Sales           | Alice Brown   | 45000.00    | 30000.00       | 1            | 15000.00      |
| Sales           | Bob Wilson    | 32000.00    | 30000.00       | 2            | 2000.00       |
| Sales           | Carol White   | 25000.00    | 30000.00       | 3            | -5000.00      |
| Tech            | David Lee     | 38000.00    | 29000.00       | 1            | 9000.00       |
| Tech            | Emma Garcia   | 20000.00    | 29000.00       | 2            | -9000.00      |

---

## Grading Rubric

### Question 1 (50 points)
- Correct CTEs structure: 15 points
- Proper JOIN operations: 10 points
- Accurate aggregations (COUNT, SUM, AVG): 10 points
- HAVING filter (> 500): 5 points
- Top category logic: 10 points
- Correct output and ordering: 10 points

### Question 2 (50 points)
- CTE or subquery structure: 10 points
- Proper JOIN operations: 10 points
- Aggregation (SUM): 5 points
- Window function - AVG OVER: 10 points
- Window function - RANK OVER: 10 points
- Calculated difference field: 5 points
- Correct filtering and ordering: 10 points

**Total: 100 points**

---

## Common Mistakes to Avoid

1. **Forgetting HAVING vs WHERE**: Use HAVING for filtering aggregated results
2. **Wrong ORDER BY**: Results must be sorted as specified
3. **Incorrect JOIN types**: INNER JOIN vs LEFT JOIN matters
4. **Window function syntax**: Remember PARTITION BY and ORDER BY clauses
5. **Column aliases**: Must match expected output exactly
6. **Date filtering**: Use proper date functions (strftime in SQLite)
7. **Numeric precision**: Be careful with decimal calculations

---

## Tips for Success

1. **Read the problem carefully**: Understand what output is expected
2. **Start with the schema**: Know what tables and columns are available
3. **Build incrementally**: Test each part of your query
4. **Use CTEs**: They make complex queries more readable
5. **Check your output**: Compare column names and data types
6. **Test edge cases**: Verify filters and conditions work correctly
7. **Format your SQL**: Proper indentation helps spot errors
