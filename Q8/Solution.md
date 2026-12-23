# Write your MySQL query statement below
```sql
SELECT V.customer_id , count(*) as count_no_trans
    FROM  visits v 
    LEFT JOIN Transactions T
    ON V.visit_id = T.visit_id
    WHERE T.TRANSACTION_ID IS NULL
    GROUP BY CUSTOMER_ID;
