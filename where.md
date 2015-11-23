### WHERE

**WHERE** is a clause that indicates you want to filter the result set to include only rows where the condition is true.

```
SELECT *
FROM accounts
WHERE created_at >= '2015-01-01'
```

* Only rows with a value greater than or equal to '2015-01-01' in the created_at column will be returned in the result set.

Common operators used with the **WHERE** clause are:

* = equals
* != not equals
* > greater than
* < less than
* >= greater than or equal to
* <= less than or equal to