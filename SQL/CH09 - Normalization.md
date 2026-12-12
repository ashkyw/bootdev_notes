# Table Relationships
Relational databases are powerful because of the relationships between the tables. These relationships help us to keep our databases clean & efficient. A relationship between tables assumes that one of these tables has a `foreign key` that references the `primary key` of another table.

### Types of Relationships
There are 3 primary types of relationships in a relational database:
  1. One-to-one
  2. One-to-many
  3. Many-to-many

![Types of relationships](https://github.com/ashkyw/bootdev_notes/blob/main/pictures/types%20of%20relationships.svg)

### One-to-One
A `one-to-one` relationship most often manifests as a field or set of fields on a row in a table. For example, a `user` will have exactly one `password`.

Settings fields might be another example of a one-to-one relationship. A user will have exactly one `email-preference` & exactly one `birfday`

# One to Many
When talking about relationships between _tables_, a one-to-many relationship is probably the most commonly used relationship.

A one-to-many relationship occurs when a single record in one table is related to potentially many records in another table.

>[!NOTE]
>The one → many relation only goes **one way**; a record in the second table **cannot** be related to multiple records in the first label!

### Examples
  * A `customers` table & an `orders` table. Each customer has `0`, `1` or many orders they've placed.
  * A `users` table & a `transactions` table. Each `user` has `0`, `1` or many transactions that they've taken part in.
```sql
CREATE TABLE customers (id INTEGER PRIMARY KEY, name TEXT NOT NULL);

CREATE TABLE orders (
  id INTEGER PRIMARY KEY,
  amount REAL NOT NULL,
  customer_id INTEGER,
  CONSTRAINT fk_customers FOREIGN KEY (customer_id) REFERENCES customers (id)
);
```
## Assignment
Create a one-to-many relationship between users & their devices.
  * Create a new table called `devices` with 4 fields:
    1. `id`: an integer primary key
    2. `mac_address`: `TEXT`
    3. `type`: `TEXT`
    4. `user_id`: an integer foreign key to the `id` field of the `users` table
```sql
CREATE TABLE users (
  id INTEGER PRIMARY KEY,
  name TEXT NOT NULL,
  age INTEGER NOT NULL,
  country_code TEXT NOT NULL,
  username TEXT UNIQUE NOT NULL,
  password TEXT NOT NULL,
  is_admin BOOLEAN
);

CREATE TABLE devices (
  id INTEGER PRIMARY KEY,
  mac_address TEXT,
  type TEXT,
  user_id INTEGER,
  FOREIGN KEY (user_id) REFERENCES users (id)
);

```
# Many to Many
A many-to-many relationship occurs when multiple records in one table can be related to multiple records in another table.
### Examples
  * A `product` table & a `suppliers` table - Products may have `0` to many suppliers, & suppliers can supply `0` to many products.
  * A `classes` table & a `students` table - Students can take potentially many classes & classes can have many students enrolled.
### Joining Table
Joining tables help define many-to-many relationships among data in a database. As an example, when defining the relationship above between products & suppliers, we would define a joining table called `products_suppliers` that constrains the primary keys from the tables to be joined.

Then, when we want to see if a supplier offers a specific product, we can look in the joining table to see if the IDs share a row.

### Unique Constraint Across Two Fields
When enforcing specific schema constraints, we may need to enforce the `UNIQUE` constraint across two different fields.
```sql
CREATE TABLE products_suppliers (
  product_id INTEGER,
  supplier_id INTEGER,
  UNIQUE (product_id, supplier_id),
  FOREIGN KEY (product_id) REFERENCES products (id),
  FOREIGN KEY (supplier_id) REFERENCES suppliers (id)
);
```
This lets multiple rows share the same `product_id` **or** `supplier_id` but it prevents any two rows from having both the same `product_id` **&** `supplier_id`.
## Assignment
Use a joining table to link users & countries
  1. Create a new table called `countries`.
     * `id`: integer primary key
     * `country_code`:`TEXT`
     * `name`: `TEXT`
  2. Create a new table called `users_countries`.
     * `country_id`
     * `user_id`
  3. Add a "unique together" constraint on those ID fields
  4. Add foreign keys for those ID fields so that each one references its respective ID in the `users` or `countries` table
```sql
CREATE TABLE users (
  id INTEGER PRIMARY KEY,
  name TEXT NOT NULL,
  age INTEGER NOT NULL,
  username TEXT UNIQUE NOT NULL,
  password TEXT NOT NULL,
  is_admin BOOLEAN
);

CREATE TABLE countries (
  id INTEGER PRIMARY KEY,
  country_code TEXT,
  name TEXT
);

CREATE TABLE users_countries (
  country_id,
  user_id,
  UNIQUE (country_id, user_id)
  FOREIGN KEY (country_id) REFERENCES users (id),
  FOREIGN KEY (user_id) REFERENCES countries (id)
);
```
# Database Normalization
Database Normalization is a method for structuring your database schema in a way that helps:
  * Improve data integrity
  * Reduce data redundancy

### What is Data Integrity
"Data integrity" refers to the accuracy & consistency of data. For example, if a user's _age_ is stored in a database, rather than their _birfday_, that data becomes incorrect automatically with the passage of time.

It would be better to _store_ a birfday & _calculate_ the age as needed.

A birfday is **raw** data - it never changes. An age is **precomputed** data - it becomes stale over time.

### What is Data Redundancy?
"Data Redundancy" occurs when the same piece of data is stored in multiple places. For example: saving the same file multiple times to different hard drives. 

Data redundancy can be problematic, especially when data in one place is changed such that the data is no longer consistent across all copies of that data.

# Normal Forms
The creator of "database normalization", [Edgar F. Codd](https://en.wikipedia.org/wiki/Edgar_F._Codd) described different "normal forms" a database can adhere to.

Common types:

### 1NF (First normal form)
  1. Every row must have a unique primary key
  2. There can be no nested tables

### 2NF (Second normal form)
  1. Every row must have a unique primary key
  2. There can be no nested tables
  3. All columns that are not part of the primary key must be dependent on the primary key, not just part of it.

### 3NF (Third normal form)
  1. Every row must have a unique primary key
  2. There can be no nested tables
  3. All columns that are not part of the primary key must be dependent on the primary key, not just part of it.
  4. All the columns not in the primary key must be dependent only on the primary key.

### BCNF (Boyce-Codd normal form)
  1. Every row must have a unique primary key
  2. There can be no nested tables
  3. All columns that are not part of the primary key must be dependent on the primary key, not just part of it.
  4. All the columns not in the primary key must be dependent only on the primary key.
  5. A column that is part of the primary key may not be dependent on a column that is not part of the primary key.

In short, first normal form is the _least_ normalized form, and Boyce-Codd is the _most_ normalized form we'll cover. 
The more normalized a database, the better its data integrity, and the less duplicate data you'll have.

![Normal forms](https://github.com/ashkyw/bootdev_notes/blob/main/pictures/Normal%20forms.svg)

# Primary Keys
Up until now, a table's primary key has only been one column. But we need to expand the definition of a primary key to allow for a _combination of columns_ (or a [composite key](https://en.wikipedia.org/wiki/Composite_key)) to be used to identify the records of a table.

In the many-to-many joining table `products_suppliers`, we used `UNIQUE (product_id, supplier_id)`to prevent duplicate pairs of IDs. We can instead declare that pair as the table's primary key:
```sql
CREATE TABLE products_suppliers (
  product_id INTEGER NOT NULL,
  supplier_id INTEGER NOT NULL,
  PRIMARY KEY (product_id, supplier_id)
);
```
Neither ID has to be unique on its own, but their combination must be. We explicitly add `NOT NULL` because SQLite allows `NULL` values in composite keys on ordinary tables.

### Candidate Keys
In some tables, it may be possible to use columns other than the primary key to uniquely identify each record. Each possible _minimal_ means of uniquely identifying records is known as a [candidate key](https://en.wikipedia.org/wiki/Candidate_key). The primary key is a candidate key, but there may be others.

**When applying database normalization, we have to consider every candidate key.**

Take a `users` table with `id` & `email` columns:
```sql
CREATE TABLE users (
  id INTEGER PRIMARY KEY,
  email TEXT UNIQUE NOT NULL,
  full_name TEXT
);
```
Both primary key `id` & unique `email` are candidate keys because they can be used to identify each row.

## Assignment
```sql
CREATE TABLE users (id INTEGER PRIMARY KEY, name TEXT NOT NULL);

CREATE TABLE countries (id INTEGER PRIMARY KEY, country_code TEXT, name TEXT);

CREATE TABLE users_countries (
  country_id INTEGER NOT NULL,
  user_id INTEGER NOT NULL,
  PRIMARY KEY (country_id, user_id),
  FOREIGN KEY (country_id) REFERENCES countries (id),
  FOREIGN KEY (user_id) REFERENCES users (id)
);
```
# Functional Dependencies
If a column's value is determined by one or more other columns, then that forms a [functional dependency](https://en.wikipedia.org/wiki/Functional_dependency)
| employee_name | department_id | department_name |
|-|-|-|
| Lane | 10 | Accounting |
| Daniel | 10 | Accounting |
| Allan | 20 | Marketing |

Here, `department_id` determines `department_name`. The data that "department 10 is Accounting" is _duplicated_ in the first & second rows. This _data redundancy_ is why data normalization cares about dependencies between columns.

# First Normal Form (1NF)

It be compliant with [first normal form](https://en.wikipedia.org/wiki/First_normal_form) (1NF for short), a database table simply needs to follow two rules:
  * It must have a unique primary key
  * A cell can't have a nested table as its value

### Example of _NOT_ 1NF
| name | age | email |
|-|-|-|
| Lane | 27 | lane@example.com |
| Lane | 27 | lane@example.com |
| Allan | 27 | allan@example.com |

The above does not adhere to 1NF. It has two identical rows, so there isn't a unique primary key for each row.

### Example of 1NF
The simplest (not the only) way to get into 1NF is to add a unique `id` column.
| id | name | age | email |
|-|-|-|-|
| 1 | Lane | 27 | lane@example.com |
| 2 | Lane | 27 | lane@example.com |
| 3 | Allan | 27 | allan@example.com |
It's worth noting that creating a composite key is also an option.

### _Almost Always_ *Adhere to 1NF*
First Normal Form is simply a good idea.

## Assignment
Add in `id` column as the primary key to make this table 1NF
```sql
CREATE TABLE companies (
  id INTEGER PRIMARY KEY,
  name TEXT NOT NULL, 
  num_employees INTEGER NOT NULL
  );
```
# Second Normal Form (2NF)
A table in [second normal form](https://en.wikipedia.org/wiki/Second_normal_form) (2NF) follows all the rules of first normal form, & one _additional_ rule:
  * Columns that belong to no candidate key must depend on every _whole_ candidate key, not just part of one.

### Example of 1NF but ***NOT*** 2NF
In this example the primary key is a combination of `first_name` & `last_name`.
| first_name | last_name | first_initial |
|-|-|-|
| Lane | Wagner | l |
| Lane | Small | l |
| Allan | Wagner | a |
This table does _not_ adhere to 2NF. The `first_initial` column is entirely dependent on the `first_name` column, rendering it _redundant_.

### Example of 2NF
One way to convert the table above to 2NF is to move `first_initial` to a new table that maps each `first_name` directly to its `first_initial`. This removes any duplicates by storing each name & initial once.
| first_name | last_name |
|-|-|
| Lane | Wagner |
| Lane | Small |
| Allan | Wagner |

| first_name | first_initial |
|-|-|
| Lane | l |
| Lane | l |
| Allan | a |

### 2NF is _usually_ a good idea
You should probably _default_ to keeping your tables in second normal form. That said, there are good reasons to deviate from it, particularly for performance reasons. When you have to query a second table that can take longer.

## Assignment
Remove the `revenue` column from the `users_companies` table.
```sql
CREATE TABLE users (id INTEGER PRIMARY KEY, name TEXT NOT NULL, age INTEGER NOT NULL);

CREATE TABLE companies (
  id INTEGER PRIMARY KEY,
  name TEXT NOT NULL,
  num_employees INTEGER NOT NULL,
  revenue REAL
);

CREATE TABLE users_companies (
  user_id INTEGER NOT NULL,
  company_id INTEGER NOT NULL,
  PRIMARY KEY (user_id, company_id)
);
```
# Third Normal Form (3NF)

A table in [third normal form](https://en.wikipedia.org/wiki/Third_normal_form) follows all the rules of second normal form, _plus_ the following rule:

  * All columns that aren't part of a candidate key are dependent _solely_ on the candidate keys. They cannot depend on a non-candidate key column.

Notice that this is only _slight"y_ different from 2NF. In 2NF, we can't have a column completely dependent on only _part_ of the candidate keys; in 3NF we can't have a column that is entirely dependent on _anything_ that ***ISN'T*** in the candidate keys.

### Example of 2NF but ***NOT*** 3NF
In this example, `id` & `email` are candidate keys, & we've chosen `id` as the primary key
| id | name | first_initial | email |
|-|-|-|-|
| 1 | Lane | l | lane.works@example.com |
| 2 | Breanna | b | breanna@example.com |
| 3 | Lane | l | lane.right@example.com |
This table _is_ in 2NF because both candidate keys are single columns, so there's no partial-key dependency. However, it's not in 3NF because `first_initial` _is_ dependent on the `name` column, which isn't a candidate key.

### Example of 3NF
One way to convert the table above to 3NF is to move `first_initial` to a new table keyed by `name`. The `name → first_initial` dependency now lives in a table where `name` is the primary key. Notice how similar this is to 2NF.

| id | name | email |
|-|-|-|
| 1 | Lane | lane.works@example.com |
| 2 | Breanna | breanna@example.com |
| 3 | Lane | lane.right@example.com |

| name | first_initial |
|-|-|
| Lane | l | 
| Breanna | b |
| Lane | l |

We could also calculate the initial from `name` instead of storing it.

### 3NF is _usually_ a good idea.
The same exact rule of thumb applies to the second & third forms.

>[!TIP]
>Optimize for data integrity & data de-duplication _first_ by adhering to 3NF. If you have speed issues, de-normalize accordingly.

## Assignment
Fix the tables.
  * Remove the `size` column from the `companies` table.
  * Change the `SELECT` statement to _calculate_ a `size` field in the result set.
```sql
CREATE TABLE companies (
  id INTEGER PRIMARY KEY,
  name TEXT NOT NULL,
  num_employees INTEGER NOT NULL
);

-- Don't touch between these comments --
INSERT INTO
  companies (name, num_employees)
VALUES
  ('Pfizer', 10000);

INSERT INTO
  companies (name, num_employees)
VALUES
  ('WorldBanc', 80);

INSERT INTO
  companies (name, num_employees)
VALUES
  ('Fantasy Quest', 30);

INSERT INTO
  companies (name, num_employees)
VALUES
  ('Walmart', 1000);

-- Don't touch between these comments --
SELECT
  *,
  IIF(num_employees > 100, 'large', 'small') AS size
FROM
  companies;
```
# Boyce-Codd Normal Form (BCNF)
A table in [BCNF](https://en.wikipedia.org/wiki/Boyce%E2%80%93Codd_normal_form) follows all the rules of third normal form, plus _one additional rule_:
  * A column that's part of a primary key can _not_ be entirely dependent on a column that's _not_ part of that primary key.

This only comes into play when there are multiple possible primary key combinations that overlap. Another name for this is "overlapping candidate keys."

Only in rare cases a table in 3NF does _not_ meet the requirements of BCNF.

### Example of 3NF but ***NOT*** BCNF

| release_year | release_date | sales | name |
|-|-|-|-|
| 2001 | 2001-01-02 | 100 | Kiss me tender |
| 2001 | 2001-01-02 | 200 | Bloody Mary |
| 2002 | 2002-04-14 | 100 | I wanna be them |
| 2002 | 2002-04-14 | 200 | He got me |

The interesting thing here is that there are three possible primary keys:
  * `release_year` + `sales`
  * `release_date` + `sales`
  * `name`

This means that by definition, this table _is_ in 2NF & 3NF because those forms only restrict how dependent a column that is _not_ part of a primary key can be.

However, this tale is _not_ in BCNF because `release_year` is entirely dependent on `release_date`.

### Example of BCNF
The easiest way to fix the table in the above example is to remove the duplicate data from `release_date`. Let's make that column `release_month_and_day`

| release_year | release_month_and_day | sales | name |
|-|-|-|-|
| 2001 | 01-02 | 100 | Kiss me tender |
| 2001 | 01-02 | 200 | Bloody Mary |
| 2002 | 04-14 | 100 | I wanna be them |
| 2002 | 04-14 | 200 | He got me |

### BCNF is _usually_ a good idea.
The same rule-of-thumb appiles to 2NF, 3NF, & BCNF. That said, it's unlikely you'll see BCNF-specific issues in practice.

>[!TIP]
>Optimize for data integrity & data de-duplication _first_ by adhering to BCNF. If you have speed issues, de-normalize accordingly.

# Rules of thumb for database design
1. Every table should always have a unique identifier (primary key)
2. 90% of the time, that unique identifier will have a single column named `id`
3. Avoid duplicate data
4. Avoid storing data that is completely dependent on other data. Instead, compute it on the fly when you need it.
5. Keep your schema as simple as you can. Optimize for a _normalized_ database first. Only denormalize for speed's sake when you start to run into performance issues.

# Query Practice
  1. Create a new table called `banks` that contain any bank-related columns that were incorrectly added to the `users` table.
  2. Create a joining table called `users_banks` with `user_id` & `bank_id` columns. Add and constraints needed to ensure there is _never_ a duplicate row with the same `user_id` & `bank_id` combination.
  3. Add foreign keys so `user_id` references `users(id)` & `bank_id` references `bank(id)`

```sql
CREATE TABLE banks (
  id INTEGER PRIMARY KEY,
  name TEXT,
  routing_number INTEGER
);

CREATE TABLE users_banks (
  user_id INTEGER,
  bank_id INTEGER,
  UNIQUE (user_id, bank_id),
  FOREIGN KEY (user_id) REFERENCES users (id),
  FOREIGN KEY (bank_id) REFERENCES banks (id)
);
```
