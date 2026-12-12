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
