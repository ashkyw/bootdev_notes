# What are aggregations?

An "aggregation" is a _single_ value that's derived by combining _several_ other values. We performed an aggregation earlier when we used the `COUNT` statement to count the number of records in a table.

### Why aggregations?
Data stored in a database should generally be stored [raw](https://wagslane.dev/posts/keep-your-data-raw-at-rest/). When we need to calculate some additional data from the raw data, we can use an _aggregation_.

Take the following `COUNT` aggregation as an example:
```sql
SELECT
  COUNT(*)
FROM
  products
WHERE
  quantity = 0;
```
This query returns the number of products that have a `quantity` of `0`. We _could_ store a count of the products in a separate database table, and increment/decrement it whenever we make changes to the `products` table - but that would be _redundant_.

It's _much simpler_ to store the products in a single place (we call this a [single source of truth](https://en.wikipedia.org/wiki/Single_source_of_truth)) & run an aggregation when we need to derive additional information from the raw data.

## Assignment
Return the number of `transactions` where the `user_id` is `6` and `was_successful` is `true`
```sql
SELECT
  COUNT(*)
FROM
  transactions
WHERE
  user_id = 6
  AND was_successful = true;
```

# SUM
The `SUM` aggregation function returns the sum of a set of values.

For example, the query below returns a single record containing a single field. The returned value is equal to the _total_ salary being collected by all of the `employees` in the `employees` table.
```sql
SELECT
  SUM(salary)
FROM
  employees;
```
Which returns
|SUM (SALARY)|
|-|
|2483|
## Assignment
Write a `query` that returns the `SUM` aggregation of the `amount`s for all of Bob's _successful_ transactions (`user_id` is `9`).
```sql
SELECT
  SUM(amount)
FROM
  transactions
WHERE
  user_id = 9 
  AND was_successful = true;
```
# MAX
As one might reasonably expect, the `MAX` function retrieves the _largest_ value from a set of values.
```sql
SELECT
  MAX(price)
FROM
  products;
```
This query looks through all the rows in the `products` table and returns the largest `price` value. Remember, it only returns the `price`, not the rest of the record. You always need to specify each field you want to query to return.
## Assignment
  * Use a `MAX` aggregation to return the `age` of the oldest `user` who is also an admin
  * Alias the returned column so that it's just named `age`
```sql
SELECT
  MAX(age) AS age
FROM
  users
WHERE
  is_admin = true;
```
# MIN
The `MIN` function works the same as the `MAX` function but finds the _lowest_ value instead of the _highest_ value.
```sql
SELECT
  product_name,
  MIN(price)
FROM
  products;
```
This query returns the `product_name` & the `price` fields of the record with the lowest `price`
## Assignment
  * Find the `MIN age` from the `users` table where `country_code = 'US'`
  * Alias the column as `age`
```sql
SELECT
  MIN(age) AS age
FROM
  users
WHERE
  country_code = 'US';
```
# GROUP BY
There are times when we need to group data based on specific values.

SQL offers the `GROUP BY` clause, which can group rows that have similar values into "summary" rows. It returns one row for each group. The interesting part is that each group can have an aggregation function applied to it that operates only on the grouped data.

### Example
Imagine we have a database of songs & albums:
|song_id|title|album_id|
|-|-|-|
|1|Crawl|10|
|2|Oakland|10|
|3|Bonfire|11|
|4|Fire Fly|11|
|5|Heartbeat|11|
|6|Sober|12|

If we want to see how many songs are on each album, we can query like this:
```sql
SELECT
  album_id,
  COUNT(song_id) AS song_count
FROM
  songs
GROUP BY
  album_id;
```
This query retrieves a count of all the songs on each album. One record is returned per album, & they each have their own `count`:
|song_id|song_count|
|-|-|
|10|2|
|11|3|
|12|1|
## Assignment
Get the balance of each `user` with **successful** transactions
  * Use `SUM` with `GROUP BY`
  * The row for each user should contain `user_id`, the `balance` alias column, from the sum of successful transaction `amount`s
```sql
SELECT
  user_id,
  SUM(amount) AS balance
FROM
  transactions
WHERE
  was_successful = true
GROUP BY
  user_id;
```
# AVG()
Just like we may want to find the `MIN` or `MAX` values within a dataset, sometimes we just want the average.

SQL offers the `AVG()` function. Similar to `MAX()`, `AVG()` calculates the average of all non-`NULL` values.
```sql
SELECT
  AVG(song_length)
FROM
  songs;
```
This query returns the average `song_length` in the `songs` table.
## Assignment
Return a single value representing the average age of all `users` where `country_code = 'US'`
```sql
SELECT
  AVG(age)
FROM
  users
WHERE
  country_code = 'US';
```
# HAVING
When we need to filter the results of a `GROUP BY` query even further, we can use the `HAVING` clause. `HAVING` specifies a search condition for a group.

The `HAVING` clause is similar to the `WHERE` clause, but operates on groups _after_ they've been grouped, rather than rows _before_ they've been grouped.
```sql
SELECT
  album_id,
  COUNT(id) AS count
FROM
  songs
GROUP BY
  album_id
HAVING
  COUNT(id) > 5;
```
This returns the `album_id` & the count of its songs, but only for albums with more than `5` songs.
## Assignment
Return the **total** amount spent by each user on **lunch** where the **balance** is > `20`
  * Return a `sender_id` & a `balance`
  * `balance` = `SUM(amount)`
  * Don't return any rows where `sender_id = NULL`
  * Only successful transactions
  * `note = 'lunch'`
  * `GROUP BY sender_id`
  * `balance > 20`
  * Order the results by `balance` ascending
```sql
SELECT
  sender_id,
  SUM(amount) AS balance
FROM
  transactions
WHERE
  sender_id IS NOT NULL
  AND note LIKE '%lunch%'
  AND was_successful = true
GROUP BY
  sender_id
HAVING
  SUM(amount) > 20
ORDER BY
  balance ASC;
```
# HAVING vs. WHERE in SQL
It's common for devs to get confused about the difference between the `HAVING` & `WHERE` clauses - they're pretty similar after all.

The difference, though, is straightforward enough:
  * A `WHERE` condition is applied to _ALL_ the data in a query _BEFORE_ it's grouped by a `GROUP BY` clause.
  * A `HAVING` condition is applied only to the _grouped rows_ that are returned _AFTER_ a `GROUP BY` is applied.

This means that if you want to filter based on the result of an aggregation, you need to use `HAVING`. If you want to filter on a value that's present in the raw data, you should use a simple `WHERE` clause.

# ROUND
Sometimes we need to round numbers, particularly when working with the results of an aggregation. We can use the `ROUND()` function to get the job done.

The SQL `ROUND()` function allows you to specify both the value, and precision you want to round.
```sql
ROUND(value, precision)
```
If no precision is given, SQL will round the value to the nearest _whole_ value:
```sql
SELECT
  ROUND(AVG(song_length))
FROM
  songs;
```
This query returns the average `song_length` from the `songs` table, rounded to the nearest whole number.

If we do provide a precision, SQL will round to that many decimal places:
```sql
SELECT
  ROUND(AVG(song_length), 1)
FROM
  songs;
```
The same query, but rounded to a single decimal place.
## Assignment
* Fix the query so that it returns as a whole number.
* Rename the resulting column to `round_age`
```sql
SELECT
  ROUND(AVG(age)) as round_age
FROM
  users
WHERE
  country_code = 'US';
```
# Query Practice
Write a query that returns two columns, the `country_code` & the average age of users for records with that `country_code`. Round the age to the nearest whole number returned as `average_age`
```sql
SELECT
  country_code,
  ROUND(AVG(age)) AS average_age
FROM
  users
GROUP BY
  country_code;
```
