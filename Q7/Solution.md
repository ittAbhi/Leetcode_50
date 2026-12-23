# Write your MySQL query statement below
```sql
SELECT product_name, year, price 
FROM Sales S
  JOIN Product P ON 
  S.PRODUCT_ID = P.PRODUCT_ID;
