### 1. Implicit SELF JOIN (Comma JOIN)
```sql  
SELECT w1.id
FROM Weather w1
JOIN Weather w2
    ON DATEDIFF(w1.recordDate, w2.recordDate) = 1
WHERE w1.temperature > w2.temperature;

-- w1 = Today's weather
-- w2 = Yesterday's weather
-- ON matches records exactly one day apart.
-- WHERE checks whether today's temperature is higher.
```
---------------------------------------------------------

### 2. Explicit SELF JOIN
```sql   
SELECT w1.id
FROM Weather w1, Weather w2
WHERE DATEDIFF(w1.recordDate, w2.recordDate) = 1
AND w1.temperature > w2.temperature;

-- w1 = Today's weather
-- w2 = Yesterday's weather
-- DATEDIFF() = 1 ensures the dates are consecutive.
-- Temperature of today must be greater than yesterday.


