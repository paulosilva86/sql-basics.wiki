### BETWEEN

The **BETWEEN** operator is used to filter the result set within a certain range. The values can be numbers, text or dates.

```
SELECT *
FROM accounts
WHERE created_at BETWEEN '2014-01-01' AND '2014-12-31'
```

* This statement filters the result set to only include accounts created in 2014.

Another way to achieve the same result.

```
SELECT *
FROM accounts
WHERE created_at >= '2014-01-01' AND created_at <= '2014-12-31'
```