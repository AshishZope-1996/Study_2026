<div class="eyebrow">
  ASHISH.ZOPE | SQL SERIES
</div>

# A Sneak Peek at the
# 75 SQL Questions

Here are a few sample questions with
answers from the **Basics & Filtering** section.

> **01** Find all employees earning more than $70,000.

    SELECT *
    FROM employees
    WHERE salary > 70000;

> **02** Find the 5 most recent orders.

    SELECT *
    FROM orders
    ORDER BY order_date DESC
    LIMIT 5;

> **03** Find customers with a missing phone number.

    SELECT *
    FROM customers
    WHERE phone IS NULL;

---

<div class="slide-footer">
  ASHISH ZOPE | DATA ENGINEERING
</div>