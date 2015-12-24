### COUNT

**COUNT** is a function that counts the number of rows in a table.

```
SELECT COUNT(*)
FROM accounts
WHERE created_at >= '2015-01-01'
```

* Will return the number of accounts created since January 1st, 2015.
