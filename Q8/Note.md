Jab question mein ye phrases aayein, **GROUP BY** ke baare mein socho:

| Question mein words / Phrases | SQL Concept |
|---|---|
| Each customer | `GROUP BY customer_id` |
| Each department | `GROUP BY department_id` |
| For every product | `GROUP BY product_id` |
| Number of employees in each department | `GROUP BY` + `COUNT()` |
| Total sales per customer | `GROUP BY` + `SUM()` |
| Average salary per department | `GROUP BY` + `AVG()` |

**Important:** Sirf "each" word dekhkar `GROUP BY` mat lagana. `GROUP BY` tab use karo jab question har category/group ke liye alag aggregate result maangta hai.


Dekho kya question har category/group ke liye separate aggregate result maang raha hai.
