### AVG

The **AVG** function works by taking a column name as an argument and returns the average value for that column.

```
SELECT type, AVG(total)
FROM invoices
WHERE account_id = 326
GROUP BY type
```

* Will return the average total value for each document type of account 326.
