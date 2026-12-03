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
# Between
We can check if the values are `between` two numbers using the `WHERE` clause in an intuitive way! The `WHERE` clause doesn't always have to be used to specify specific IDs or values. We can also use it to help narrow down our result set. 
```sql
SELECT
  employee_name
  salary
FROM
  employees
WHERE
  salary BETWEEN 30000 and 60000;
```
This query returns all the employees `name` & `salary` fields for any rows where the `salary` is `BETWEEN` 30,000 and 60,000 inclusively! We can also query results that are `NOT BETWEEN` two specified values.
```sql
SELECT
  product_name,
  quantity
FROM
  products
WHERE
  quantity NOT BETWEEN 20 AND 100;
```
This query returns all the product names and quantities where the quantity was not between `20` and `100`. We can use conditionals to make the results of our query as specific as we need them to be.
### Assignment
Return the `name` and `age` fields of all users `BETWEEN` 18 & 30
```sql
SELECT
  name,
  age
FROM
  users
WHERE
  age BETWEEN 18 and 30;
```
# Distinct
Sometimes we want to retrieve records from a table without getting back any duplicates.

For example, we may want to know all the different companies our employees have worked at previously, but we don't want to see the same company multiple times in the report.

## SELECT DISTINCT
SQL offers us the `DISTINCT` keyword that removes duplicate records from the resulting query.
```sql
SELECT DISTINCT
  previous_company
FROM
  employees;
```
This only returns one row for each unique `previous_company` value.
### Assignment
Run a `DISTINCT` query to get all the unique `country_code`s.
```sql
SELECT DISTINCT
  country_code
FROM
  users;
```
# Logical Operators - AND
We often need to use _multiple_ conditions to retrieve the exact information we want. We can begin to structure much more complex queries by using multiple conditions together to narrow down the search results of our query.

The logical `AND` operator can be used to narrow down our result sets even more!
```sql
SELECT
  product_name,
  quantity,
  shipment_status
FROM
  products
WHERE
  shipment_status = 'pending'
  AND quantity BETWEEN 0 and 10;
```
This only retrieves records where _both_ the `shipment_status` is "pending" _AND_ the `quantity` is between `0` and `10`.

## Comparison Operators
All of the following operators are supported in SQL. The `=` is the one to look out for. It's not `==` like in many other languages.
  * `=`
  * `<`
  * `>`
  * `<=`
  * `>=`
  * `<>` or `!=`

### Assignment
Retrieve all columns from all users in `CA` & under `18`
```sql
SELECT
  *
FROM
  users
WHERE
  country_code = 'CA' AND age < 18;
```
# OR
Hey, look. SQL has all logic checks!
```sql
SELECT
  product_name,
  quantity,
  shipment_status
FROM
  products
WHERE
  shipment_status = 'out of stock'
  OR quantity BETWEEN 10 and 100;
```
This query retrieves records where _either_ the `shipment_status` condition _or_ the `quantity` condition is met.

## Order of Operations
You can group logical operations with parentheses to specify the [order of operations](https://www.mathsisfun.com/operation-order-pemdas.html)
```sql
(
  this
  AND that
)
OR something_else
```
### Assignment
Count the users from `US` or `CA` under `18`, Alias the count as junior_count
```sql
SELECT
  COUNT(*) AS junior_count
FROM
  users
WHERE
  (
    country_code = 'US'
    OR country_code = 'CA'
  )
  AND age < 18;
```
# In
Another variation to the `WHERE` clause we can use is the `IN` operator. `IN` returns `true` if the first operand matches _any_ of the values in the second operand, and `false` otherwise. The `IN` operator is shorthand for multiple `OR` conditions.

These two queries are equivalent
```sql
SELECT
  product_name,
  shipment_status
FROM
  products
WHERE
  shipment_status IN ('shipped', 'preparing', 'out of stock');
```
```sql
SELECT
  product_name,
  shipment_status
FROM
  products
WHERE
  shipment_status = 'shipped'
  OR shipment_status = 'preparing'
  OR shipment_status = 'out of stock';
```
### Assignment
Write a `SELECT` statement that returns `name`, `age`, & `country_code`
```sql
SELECT
  name,
  age,
  country_code
FROM
  users
WHERE
  country_code IN ('US', 'CA', 'MX');
```
# Like
Sometimes we don't have the luxury of knowing _exactly_ what it is we need to query. Have you ever wanted to look up a song or a video but you only remember _part_ of the name? SQL offers us an option for when we're in situation `LIKE` this.

The `LIKE` keyword allows for the use of the `%` & `_` wildcard operators. 
## `%` Operator
The `%` operator will match zero or more characters. We can use this operator within our query string to find more than just exact matches, depending on where we place it.

Product starts with banana:
```sql
SELECT
  *
FROM
  products
WHERE
  product_name LIKE 'banana%';
```
Product ends with banana:
```sql
SELECT
  *
FROM
  products
WHERE
  product_name LIKE '%banana';
```
Product contains banana:
```sql
SELECT
  *
FROM
  products
WHERE
  product_name LIKE '%banana%';
```
### Assignment
Return all fields for records in the `users` table where the user's `name` starts with `Bo`
```sql
SELECT
  *
FROM
  users
WHERE
  name LIKE 'Bo%';
```
# `_` operator
Matches only a _single_ character.
```sql
SELECT
  *
FROM
  products
WHERE
  product_name LIKE '_oot';
```
Above matches products like:
  * boot
  * root
  * foot
```sql
SELECT
  *
FROM
  products
WHERE
  product_name LIKE '__oot';
// Note two underscores
```
Above matches products like:
  * shoot
  * groot

### Assignment
Return all fields from `users` for users whose names start with `Bo` & are exactly 5 characters long.
```sql
SELECT
  *
FROM
  users
WHERE
  name LIKE '%Bo___';
```
### Query Practice
Write a query that returns every user from the `users` table, including all columns, plus an additional column named `discount_percent`
`discount_percent` should have an integer value of `10` or `0`, depending on if the user matches any discount condition
```sql
SELECT
  *,
  IIF(
    age > 55
    OR country_code = 'CA',
    10,
    0
  ) AS discount_percent
FROM
  users;
```
