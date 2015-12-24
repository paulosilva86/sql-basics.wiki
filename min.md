### MIN

**MIN** is a function that takes the name of a column as an argument and returns the smallest value in that column.

```
SELECT type, MIN(total)
FROM invoices
WHERE account_id = 326
GROUP BY type
```

* Will return the minimum total value for each document type of account 326.
