### LIMIT

**LIMIT** is a clause that lets you specify the maximum number of rows the result set will have.

```
SELECT *
FROM accounts
ORDER BY created_at DESC
LIMIT 5
```

* Returns the 5 most recent accounts created.