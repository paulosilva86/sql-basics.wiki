### OR

The **OR** operator can also be used to combine more than one condition in a WHERE clause. The **OR** operator evaluates each condition separately and if any of the conditions are true then the row is added to the result set.

```
SELECT *
FROM accounts
WHERE email LIKE '%@rupeal.com' OR email LIKE '%@invoicexpress.com'
```

* **OR** is an operator that filters the result set to only include rows where either condition is true.