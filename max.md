### MAX

**MAX** is a function that takes the name of a column as an argument and returns the largest value in that column.

```
SELECT type, MAX(total)
FROM invoices
WHERE account_id = 326
GROUP BY type
```

* Will return the maximum total value for each document type of account 326.
