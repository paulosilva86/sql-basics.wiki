### ROUND

**ROUND** is a function that takes a column name and an integer as an argument. It rounds the values in the column to the number of decimal places specified by the integer.

```
SELECT type, ROUND(AVG(total_before_taxes), 2)
FROM invoices
WHERE account_id = 326
GROUP BY type
```

* Will return the average total value for each document type of account 326 rounded to 2 decimal places.
