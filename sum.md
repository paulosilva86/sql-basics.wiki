### SUM

**SUM** is a function that takes the name of a column as an argument and returns the sum of all the values in that column.

```
SELECT type, SUM(total_before_taxes)
FROM invoices
WHERE account_id = 326
GROUP BY type
```

* Will return the sum of the total before taxes column for each document type of account 326 (Invoice, Credit Note, Receipt, etc.).
