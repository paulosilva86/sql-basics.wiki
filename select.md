### SELECT

**SELECT** statements are used to fetch data from a database.

```
SELECT email, name
FROM accounts
```

* **email** and **name** specify the columns to query data from. 
* **FROM accounts** specifies the name of the table to query data from.

You can also query data from all columns in a table with SELECT *.

```
SELECT *
FROM accounts
```

### SELECT DISTINCT

**SELECT DISTINCT** is used to return unique values in the result set. It filters out all duplicate values.

```
SELECT DISTINCT language
FROM accounts
```