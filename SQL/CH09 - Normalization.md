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
