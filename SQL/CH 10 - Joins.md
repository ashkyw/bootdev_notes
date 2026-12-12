# Joins
Joins are one of the most important features that SQL offers. Joins allow us to make use of the relationships we have set up between our tables. In short, joins allow us to query multiple tables at the _same time_.

### Inner Join
The simplest & most common type of join in SQL is the `INNER JOIN`. By default, a `JOIN` command is an `INNER JOIN`. An `INNER JOIN` returns all of the records in a `table_a` that have matching records in `table_b` as demonstrated by the following Venn diagram.

![Inner Join]([https://github.com/ashkyw/bootdev_notes/blob/main/pictures/joins.svg](https://github.com/ashkyw/bootdev_notes/blob/main/pictures/inner%20join.svg))

### ON
To perform a table join, we need to tell the database how to "match up" the rows from each table. The `ON` clause specifies the columns from each table that should be compared.

When the same column name exists in both tables, we have to **specify which table each column comes from** using the table name (or an alias) followed by a `.` before the column name.
```sql
SELECT
  *
FROM
  employees
  INNER JOIN departments ON employees.department_id = departments.id;
```
In this query:
  * `employees.department_id` refers to the `department_id` column form the `employees` table.
  * `departments.id` refers to the `id` column from the `departments` table.

The `ON` clause ensures that rows are matched based on these columns, creating a relationship between the two tables.

The query above returns _all_ the fields from _both_ tables. The `INNER` keyword only affects the number of _rows_ returned, not the number of _columns_. The `INNER JOIN` filters rows based on matching `department_id` and `id`, while the `SELECT *` ensures all columns from both tables are included.

### Why is this important?
In many database, different tables might share the column names, such as `id`. If you don't specify the table name (or alias) for a column, the database won't know which column to use for the join. For example, writing `ON id = id` won't work because the database can't distinguish between the `id` columns in each table.

## Assignment
Write a simple join between the `users` table & the `countries` table.
  * Write an `INNER JOIN` between `users` & `countries` respectively
  * Return _all_ fields from both tables
  * Join on the `country_code` field
```sql
SELECT
  *
FROM
  users
  INNER JOIN countries ON countries.country_code = users.country_code;
```

# Namespacing on Tables
When working with multiple tables, you can specify which table a field belongs to using a `.`. For Example:
> `table_name.column_name`
```sql
SELECT
  students.name,
  classes.name
FROM
  students
  INNER JOIN classes ON classes.class_id = students.class_id;
```
The above returns the `name` field from the `students` table _and_ the `name` field from the `classes` table.
## Assignment
Adjust the query to:
  * Return the `name` & `age` fields from the `users` table
  * Return the `name` field form the `countries` table & rename it to `country_name`.
  * Sort by `country_name` in ascending order.
```sql
SELECT
  users.name,
  users.age,
  countries.name AS country_name
FROM
  users
  INNER JOIN countries ON countries.country_code = users.country_code
ORDER BY
  country_name ASC;
```
# Left Join
A `LEFT JOIN` will return every record from `table_a` regardless of whether or not any of those records have a match in `table_b`. A left join will _also_ return any matching records from `table_b`. Here's the Venn Diagarm
![Left Join](https://github.com/ashkyw/bootdev_notes/blob/main/pictures/left%20join.svg)
A small trick you can do to make writing the SQL query easier is to define an alias for each table.
```sql
SELECT
 e.name,
 d.name
FROM
 employees e
 LEFT JOIN departments d ON e.department_id = d.id;
```
Notice the simple alias declarations `e` & `d` for `employees` & `departments`
## Assignment
Join the `users` & `transactions` tables on `user_id` & `transactions.user_id`
 * Return the following:
   1. User's `name` as `name`
   2. Sum of all users transaction `amount`s as `transaction_sum`
   3. The count of all their transactions as `transaction_count`
 * Group the data by user's `id`
 * Order by `transaction_sum` in descending order
 * Be sure to still return user records for users who have no transactions
 * Do _not_ alias the tables.
```sql
SELECT
  users.name,
  SUM(transactions.amount) AS transaction_sum,
  COUNT(transactions.id) AS transaction_count
FROM
  users
  LEFT JOIN transactions ON users.id = transactions.user_id
GROUP BY
  users.id
ORDER BY
  transaction_sum DESC;
```
# Right Join
A `RIGHT JOIN` is, as you may expect, the opposite of a `LEFT JOIN`. It returns all records from `table_b` regardless of matches, and all matching records between the two tables.

![Right Join](https://github.com/ashkyw/bootdev_notes/blob/main/pictures/right%20join.svg)
A `RIGHT JOIN` is just a `LEFT JOIN` with the order of the tables switched, so in most cases `LEFT JOIN` is preferred for readability.

# Full Join
A `FULL JOIN` combines the result set of the `LEFT JOIN` & `RIGHT JOIN` commands. It returns _all_ records from both `table_a` & `table_b` regardless of whether or not they have matches.
![Full Join](https://github.com/ashkyw/bootdev_notes/blob/main/pictures/full%20join.svg)
