### LIKE

**LIKE** is a special operator used with the WHERE clause to search for a specific pattern in a column.

```
SELECT *
FROM accounts
WHERE organization_name LIKE 'test'
```

**%** is a wildcard character that matches zero or more missing letters in the pattern.

```
SELECT *
FROM accounts
WHERE email LIKE '%@rupeal.com'
```