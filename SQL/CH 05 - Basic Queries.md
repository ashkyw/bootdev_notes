# AS clause in SQL
Sometimes we need to structure the data we return from our queries in a specific way. An `AS` clause allows us to "alias" a piece of data in our query. The alias exists only for the duration of the query

## AS keyword
The following queries return the same data:
```sql
SELECT
  employee_id AS id,
  employee_name AS name
FROM
  employees;
```
```sql
SELECT
  employee_id,
  employee_name
FROM
  employees;
```
The difference is that the results from the aliased query would have column names `id` & `name` instead of `employee_id` & `employee_name`
### Assignment
Rename the note field to `birthday_message`
```sql
SELECT
  note AS birthday_message,
  amount
FROM
  transactions
WHERE
  sender_id = 10;
```

# SQL Functions
SQL is a programming language, & like nearly all programming languages, it supports functions. We can use functions & aliases to _calculate_ new columns in a query. This is similar to how you might use formulas in Excel.
> [!NOTE]
> A calculated column is a new column that doesn't exist in the original table but is created on the fly when you run a query.

## The IIF Function
In SQLite, the `IIF` function works like a [ternary expression](https://book.pythontips.com/en/latest/ternary_operators.html). For example:
```sql
IIF(carA > carB, 'Car A is bigger', 'Car B is bigger')
```
If `carA` is greater than `carB`, this statement evaluates to the string `'Car A is bigger'`. Otherwise, it evaluates to `'Car B is bigger'`.

Here's how we can use `IIF()` & a `directive` alias to add a new calculated column to our result set:

```sql
SELECT
  quantity,
  IIF(quantity < 10, 'Order more', 'In Stock') AS directive
FROM
  products;
```
|quantity|directive|
|-|-|
|4|Order More|
|25|In Stock|

# Assignment
Create a function and alias it to the `audit` column
```sql
SELECT
  *,
  IIF(was_successful = true, 'No action required', 'Perform an audit') AS audit
FROM
  transactions;
```
