# Subqueries
Sometimes a single query is not enough to retrieve the specific records we need.

It's possible to run a query on the _result set_ of another query - a query within a query. This is called a subquery.

Subqueries can be very useful in situations where you need to retrieve specific data that wouldn't be accessible by querying a single table.

### Querying Multiple Tables
Here's an example of a subquery:
```sql
SELECT
  id,
  song_name,
  artist_id
FROM
  songs
WHERE
  artist IN (
    SELECT
      id
    FROM
      artists
    WHERE
      artist_name LIKE 'Rick%'
  );
```
This query selects all the `id`s, `song_name`s, & `artist_id`s from the `songs` table that are _written by artists whose name starts with `Rick`_. Notice that the subquery allows us to use information from a different table - in this case the `artists` table

### Subquery Syntax
The only syntax unique to a subquery is in the `()` surrounding the nested query. Instead of `IN` use comparison operators like `=`, `<`, or `>` if the subquery returns a single value.

## Assignment
Use a subquery to return all transactions details for the user with the name `David`
```sql
SELECT
  *
FROM
  transactions
WHERE
  user_id IN (
  SELECT
    id
  FROM
    users
  WHERE
    name = 'David'
  );
```
# Subqueries
Let's trace how the two `SELECT` statements work together in the song example:
```sql
SELECT
  id,
  song_name,
  artist_id
FROM
  songs
WHERE
  artist_id IN (
    SELECT
      id
    FROM
      artists
    WHERE
      artist_name LIKE 'Rick%'
  );
```
* The **inner query** finds the IDs of artists whose names start with `Rick`
* The **outer query** finds songs whose `artist_id` matches _any_ of those IDs.

So the inner query supplies the values for `IN` to check. Even if it finds just one artist, there could be many songs that belong to them.
### Query Practice
Write a SQL statement with a subquery that retrieves the **full user records** for every user who:
*  Matches the `sender_id` in a transaction with "invoice" or "tax" mentioned anywhere in the transaction `note`
*  ***AND*** is ***NOT*** an admin
```sql
SELECT
  *
FROM
  users
WHERE
  id IN(
  SELECT
    sender_id
  FROM
    transactions
  WHERE
    note LIKE '%invoice%'
    OR note LIKE '%tax%'
  )
  AND is_admin = false;
```
# No Tables
When working on a back-end application, this doesn't come up often, but it's important to remember that SQL is a **full programming language**. We usually use it to interact with data stored in tables, but it's quite flexible & powerful. For example, you can `SELECT` information that's simply calculated with no tables necessary.
```sql
SELECT
  5 + 10 AS sum;

-- 15
```
## Assignment
Write a query that returns all columns for all `users` who are more than `40` years old.

The table stores age in _days_, in the `age_in_days` field. Use a subquery to convert `40 years → days` & filter on that. Assume every year has `365` days
```sql
SELECT
  *
FROM
  users
WHERE
  age_in_days > (
    SELECT
      365 * 40
  );
```
