# Short Response: Creating Tables and Aggregates

Answer each question below. Write in complete sentences (3–5 per answer).

--- ps i did these in google docs hence the pasting :)

## Question 1

What is a data type? Why does it matter what type you assign to a column? Give an example of what could go wrong if you used the wrong type.

**Your answer:**

A data type tells the database what kind of value a column can hold, like a number, text, or date. It matters because if you use the wrong type, things can break. For example, if you store a price as text instead of a number, the math won't work correctly.

---

## Question 2

What is a constraint? Name two constraints and explain what each one enforces.

**Your answer:**

A constraint is a rule that controls what data is allowed in a column. NOT NULL means the column can't be empty. UNIQUE means every value in that column has to be different

---

## Question 3

What is the difference between `WHERE` and `HAVING`? Can you use both in the same query? If so, what does each one do?

**Your answer:**

WHERE filters rows before grouping and HAVING filters groups after grouping. Yes you can use both in the same query. WHERE runs first to remove rows then HAVING runs after to remove groups.

---

## Question 4

What is a seed file? Why is seeding important when working on a team?

**Your answer:**

A seed file is a file that automatically adds starting data into your database. It's important for teams because everyone gets the same data so nothing breaks when someone new sets up the project.

---

## Question 5

You have a table called `orders` with a `customer_name` column and a `total` column. Write a SQL query that shows each customer's total spending, but only includes customers who have spent more than $100 in total.

```sql
--
SELECT customer_name, SUM(total) AS total_spending
FROM orders
GROUP BY customer_name
HAVING SUM(total) > 100;
```
