### AND

Sometimes you want to combine multiple conditions in a WHERE clause to make the result set more specific and useful. One way of doing this is to use the **AND** operator.

```
SELECT *
FROM accounts
WHERE email LIKE '%@rupeal.com' AND language = 'en'
```

* **AND** is an operator that combines two conditions. Both conditions must be true for the row to be included in the result set.