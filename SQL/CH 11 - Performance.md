# SQL Indexes

An index is an in-memory structure that ensures that queries we run on a database are _performant_.

Most database indexes are just [binary trees](https://en.wikipedia.org/wiki/Binary_tree) or [B-trees](https://en.wikipedia.org/wiki/B-tree)! [RAM](https://en.wikipedia.org/wiki/Random-access_memory) [disk](https://en.wikipedia.org/wiki/Computer_data_storage), & it makes it easy to look up the location of an entire row.

`PRIMARY KEY` columns are indexed by default, ensuring you can look up a row by its `id` very quickly. However, if you have other columns that you want to be able to do quick lookups on, you'll need to _index_ them.

### CREATE INDEX
```sql
CREATE INDEX index_name ON table_name (column_name);
```
It's fairly common to name an index after the column it's created on with a suffix of `_idx`
## Assignment
Add an index on the `email` field called `email_idx`
```sql
CREATE INDEX email_idx ON users (email);
```
# Index Review
As we discussed, an index is a data structure that can perform _quick lookups_. By indexing a column, we create a new in-memory structure, usually a B-tree, where the values in the indexed column are sorted into the tree to keep lookups fast. In terms of Big-O complexity, a B-tree index ensures that lookups are `O(log(n))`.

### Shouldn't we index everything?
While indexes make specific kinds of lookups much faster, they also add performance overhead - they can slow down a database in other ways.

Think about it: if you index every column, you could have hundreds of B-trees in memory! That needlessly bloats the memory usage of your database. It also means that each time you _insert_ a record, that record needs to be added to _many_ trees, slowing down your insert speed.

The rule of thumb is simple:
> Add indexes to columns you _know_ you'll be doing frequent lookups on. Leave everything else un-indexed. You can always add another index later.

# Multi-Column Indexes
Multi-column indexes are useful for the exact reason you might think - they speed up lookups that depend on _multiple_ columns.

### CREATE INDEX
```sql
CREATE INDEX first_name_last_name_age_idx ON users (first_name, last_name, age);
```
A multi-column index is sorted by the first column first, the second column next, etc. A lookup on _only_ the first column in a multi-column index gets almost all of the performance improvements that it would get from its own single-column index. However, lookups on only the second or third column will have very degraded performance.

### Rule of thumb
Unless you have specific reasons to do something special, only add multi-column indexes if you're doing frequent lookups on specific combinations of columns.

## Assignment
Add an index on the `user_id` & `recipient_id` columns called `user_id_recipient_id_idx`
```sql
CREATE INDEX user_id_recipient_id_idx ON transactions (user_id, recipient_id);
```

# Denormalizing for speed
As it turns out, data integrity & deduplication come at a cost, & that cost is _usually_ speed.

Joining tables together, using subqueries, performing aggregations, & running post-hoc calculations _take time_. At very large scales these advanced techniques can actually become a ***HUGE*** performance toll on an application - sometimes grinding the database server to a halt.

Storing duplicate information can drastically speed up an application that needs to look it up in _different_ ways. For example, if you store a user's country information right on their user record, no expensive join is required to load their profile page. 

That being said, _denormalize at your own risk!_ Denormalizing a database incurs a large risk of inaccurate & buggy data. 

It should be used as a "last resort" in the name of speed.

# SQL Injection
SQL is a _very_ common way hackers attempt to cause damage or breach a database.
![XCKD](https://github.com/ashkyw/bootdev_notes/blob/main/pictures/xkcdsqlinjection.png)
The joke here is that if someone was using this query:
```sql
INSERT INTO
  students (name)
VALUES
  (?);
```
And the "name" of the student was `Robert'); DROP TABLE students;--` then the resulting SQL query would look like this:
```sql
INSERT INTO
  students (name)
VALUES
  ('Robert');

DROP TABLE students;

--');
```
As you can see, this it actually two queries! The first on inserts "Robert" into the database, & the second one _deletes the `students` table!_

### Protecting against SQL injection
You need to be aware of SQL injection attacks, but to be honest, the solution these days is simply to use a modern SQL library that sanitizes inputs. We don't often need to sanitize inputs by hand at the application level anymore.

For example, the Go standard library's SQL package automatically protects against SQL injection attacks if [used properly](https://go.dev/doc/database/sql-injection).

In short, don't interpolate user input into raw query strings yourself - make sure your database library has a way to sanitize inputs, & pass user-provided values into that.
