# Write your MySQL query statement below
```sql
SELECT TWEET_ID
FROM TWEETS
WHERE CHAR_LENGTH(CONTENT) > 15;


-- SELECT TWEET_ID  FROM  TWEETS
--     WHERE LENGTH(CONTENT) > 15; -- LENGTH() is not good here.
```

**Length** : return length of bytes.

## Comparison
\| **Feature** \| **Length()** \| \| **CHAR_LENGTH()** \|
\| Counts \| Bytes \| \| Characters \|
\| English text \| Usually same \| \| Usually same \|
\| Hindi text \| More bytes \| \| Character count \|
