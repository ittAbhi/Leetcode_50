
# Write your MySQL query statement below
```sql
SELECT NAME FROM CUSTOMER

    -- WHERE NOT REFEREE_ID = 2 OR REFEREE_ID IS NULL;
    
    -- both are same

    WHERE REFEREE_ID != 2 OR REFEREE_ID IS NULL;
