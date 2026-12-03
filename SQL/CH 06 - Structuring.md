# LIMIT
Sometimes we don't want to retrieve _every_ record from a table. For example, it's common for a production database table to have millions of rows, and `SELECT`ing all of them might crash your system! 
`LIMIT` can be used at the end of a `SELECT` statement to set a cap on the number of records returned
```sql
SELECT
  *
FROM
  products
WHERE
  product_name LIKE '%berry%'
LIMIT
  50;
```
The above retrieves all the records from the `products` table where the name contains the word _berry_. If we ran this query an the Amazon database, it would almost certainly return _a lot_ of records.

The `LIMIT` clause only allows the database to return _up_ to 50 records matching the query. This means that if there aren't that many records matching the query, `LIMIT` will not have an effect.

## Assignment
Write a query that returns all rows & fields from the `transactions` table
  * Any record where the `note` field has the word `lunch` in it.
  * The query should return at most 5 records
```sql
SELECT
  *
FROM
  transactions
WHERE
  note LIKE '%lunch%'
LIMIT
  5;
```
# ORDER BY
SQL also offers us the ability to sort the results of a query using `ORDER BY`. By default, the `ORDER BY` keyword sorts records by the given field in ascending order, or `ASC`. However, `ORDER BY` supports descending order using the keyword `DESC`

This query returns the `name`, `price`, & `quantity` fields from the `products` table sorted by `price` in ascending order:
```sql
SELECT
  name,
  price,
  quantity
FROM
  products
ORDER BY
  price;
```
This query returns the `name`, `price`, & `quantity` fields from the `products` table sorted by `price` in descending order:
```sql
SELECT
  name,
  price,
  quantity
FROM
  products
ORDER BY
  quantity DESC;
```
## Assignment
Write a query that lists all the records in the `transactions` table where:
  * `amount` is `BETWEEN` $10 & $80
  * Sorted by `amount` in descending order
```sql
SELECT
  *
FROM
  transactions
WHERE
  amount BETWEEN 10 and 80
ORDER BY
  amount DESC;
```
# ORDER BY and LIMIT
When using both `ORDER BY` clause must come _first_
## Assignment

```sql
SELECT
  *
FROM
  transactions
WHERE
  amount BETWEEN 10 AND 80
ORDER BY
  amount DESC
LIMIT
  4;
```
## Query Practice
Write a query to the `users` table that:
  * Returns `name`, & `username` for every user with a `password` = `backendDev` `welovebootdev` or `SQLrocks`
  * Orders the records an ascending order
```sql
SELECT
  name,
  username
FROM
  users
WHERE
  password = 'backendDev'
  OR password = 'welovebootdev'
  OR password = 'SQLrocks'
ORDER BY
  name;
```
