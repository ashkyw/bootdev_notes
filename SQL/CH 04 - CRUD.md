# CRUD
CRUD is an acronym that describes the four basic ways applications work with stored data: `CREATE`, `READ`, `UPDATE`, & `DELETE`. These four operations are the bread & butter of nearly every database & map directly to a lot of real-world application functionality.

  * `CREATE`: sign up a new user, post a comment
  * `READ`: load a user's profile, view a list of products
  * `UPDATE`: edit a comment, change your password
  * `DELETE`: remove a post, close an account

### Assignment
Determine what SQL command can be used for a `READ` operation.
```sql
SELECT *
FROM crud;
```
# Insert Statement
Tables are pretty useless without data in them. In SQL we can add records to a table using an `INSERT INTO` statement. When using an `INSERT` statement we must first specify the `table` we are inserting the record into, followed by the `fields` within that table we want to add `VALUES` to. Text values go in `,,` single quotes.
```sql
INSERT INTO
 employees (id, name, title)
VALUES
 (1, 'Allan','Engineer');
```
### Assignment
Insert new records into our table
```sql
INSERT INTO
  users(id, name, age, country_code, username, password, is_admin)
VALUES
  (1, 'David', 34, 'US', 'DavidDev', 'insertPractice', false),
  (2, 'Samantha', 29, 'BR', 'Sammy93', 'addingRecords!',  false);
```
# Auto Increment
Many dialects of SQL support an `AUTO INCREMENT` feature. When inserting records into a table with `AUTO INCREMENT` enabled, the database will assign the next value _automatically_. In SQLite, an integer `id` field that has the `PRIMARY KEY` constraint will auto-increment by default!
## IDs
Depending on how your database is set up, you may be using traditional `id`s or you may be using [UUIDs](https://en.wikipedia.org/wiki/Universally_unique_identifier). SQL doesn't support auto-incrementing a `uuid`, so if your database is using them your server will have to handle the changing `uuid`s for each record.

## `AUTO INCREMENT` in SQLite
We are using traditional `id`s in our database, so we can take advantage of the auto-increment feature. Different dialects of SQL will implement this feature differently, but in SQLite any column that has the `INTEGER PRIMARY KEY` constraint will auto-increment! So we can omit the `id` field within the `INSERT` statement & allow the database to automatically add that field for us!

### Assignment
Modify the table to compensate for auto-incrementing
```sql
INSERT INTO
  users(name, age, country_code, username, password, is_admin)
VALUES
  ('Lance', 20, 'US', 'LanChr', 'bootdevisbest', false),
  ('Tiffany', 28, 'US', 'Tifferoon', 'autoincrement',  true);
```
# Manual Entry
Manually `INSERT`ing every single record in a database would be an _extremely_ time-consuming task! Working with raw SQL as we are now is _not_ super common when designing backend systems.

When working with SQL within a software system, like a backend web application, you'll typically have acccess to a programming language such as Go or Python. For example, a backend server written in Go can use string concatenation to dynamically create SQL statements, & that's how it's usually done!
```go
sqlQuery := fmt.Sprintf(`
INSERT INTO users(name, age, country_code)
VALUES ('%s', %v, '%s');
`, user.Name, user.Age, user.CountryCode)
```
## SQL Injection
The example above is an oversimplification of what _really_ happens when you access a database in Go, in essence, it's correct. String interpolation is how production systems access databases. That said, it must be done _carefully_ to not be a [security vulnerability](https://en.wikipedia.org/wiki/SQL_injection).
# Count
We can use a `SELECT` statement to get a _count_ of the records within a table. This can be very useful when we need to know _how many_ records there are, but we don't particularly care what's in them.
```sql
SELECT
 COUNT(*)
FROM
 employees;
```
### Assignment
```sql
SELECT
  COUNT(*)
FROM
  users;
```
# WHERE clause
In order to keep learning about CRUD operations in SQL, we need to learn how to make the instructions we send to the database more specific. SQL accepts a `WHERE` statement within a query that allows us to be very specific with our instructions.

If we were unable to specify the record we wanted to `READ`, `UPDATE`, or `DELETE` making queries to a database would be frustrating & very inefficient.

## Using a WHERE clause

Saw we had _over_ 9000 records in our `users` table. We often want to look at specific user data within that table without retrieving _all_ the other records in the table. We can use a `SELECT` statement followed by a `WHERE` clause to specify which records to retrieve. The `SELECT` statement stays the same, we just _add_ the `WHERE` clause to the end of the `SELECT`
```sql
SELECT
  name
FROM
  users
WHERE
  power_level >= 9000;
```
### Assignment
```sql
SELECT
  username
FROM
  users
WHERE
  is_admin = true;
```
# Finding NULL values
You can use a `WHERE` clause to filter values by whether or not they're `NULL`.
## IS NULL
```sql
SELECT
  name
FROM
  users
WHERE
  first_name IS NULL;
```
## IS NOT NULL
```sql
SELECT
  name
FROM
  users
WHERE
  first_name IS NOT NULL;
```
### Assignment
```sql
SELECT
  *
FROM
  transactions
WHERE
  sender_id IS NOT NULL;
```
# Delete
When a user deletes their account on Twitter, or deletes a comment on a YouTube video, that data needs to be removed from its respective database.

## DELETE statement
A `DELETE` statement removes all records from a table that match the `WHERE` clause. As an example:
```sql
DELETE FROM employees
WHERE
  id = 251;
```
This `DELETE` statement removes all records from the `employees` table that have an id of `251`!
### Assignment
```sql
DELETE FROM users
WHERE
  id = 2;
```
# Danger of deleting data
Deleting data can be a dangerous operation. Once removed, data can be really hard if not _impossible_ to restore! Let's talk about a couple of common ways back-end engineers protect against losing valuable customer data.

[!Video](https://storage.googleapis.com/qvault-webapp-dynamic-assets/lesson_videos/backing-up-dbs-1920x1080.mp4)

>[!TIP]
> When writing a manual `DELETE`, first run a `SELECT` with the same `WHERE` clause to preview the affected rows.

## Strategy 1 - Backups
If you're using a cloud-service like GCP's Cloud SQL or AWS's RDS you should _always_ turn on automated backups. They take an automatic snapshot of your entire database on some interval, and keep it around for some length of time.

**You should have a backup strategy for production databases.**

## Strategy 2 - Soft Deletes
A "soft delete" is when you don't _actually_ delete data from your database, but instead just "mark" the data as deleted. For example, you might set a `deleted_at` date on the row you want to delete. Then, in your queries you ignore anything that has a `deleted_at` date set. The idea is that this allows your application to behave as if it's deleting data, but you can always go back and restore any data that's been removed.

You should probably only soft-delete if you have a specific reason to do so. Automated backups should be "good enough" for most applications that are just interested in protecting against developer mistakes.

# Update Query in SQL
Whenever you update your profile picture or change your password online, you are changing the data in a field on a table in a database! Imagine if every time you accidentally messed up a tweet on Twitter, you had to delete the entire tweet & post a new one instead of just editing it...

## Update Statement
The `UPDATE` statement in SQL allows us to update the fields of a record. We can even update many records depending on how we write the statement.

An `UPDATE` statement specifies the table that needs to be updated, followed by the fields & their new values by using the `SET` keyword. Lastly a `WHERE` clause indicates the record(s) to update.
```sql
UPDATE employess
SET
 job_title = `Backend Engineer`,
 salary = 150000
WHERE
 id = 251;
```
### Assignment
`UPDATE` Lane's record so `is_admin` is `true`!
```sql
UPDATE users
SET
  is_admin = true
WHERE
  name = 'Lane';
```
# Object-Relational Mapping (ORMs)
An [Object Relational Map](https://en.wikipedia.org/wiki/Object%E2%80%93relational_mapping) or an _ORM_ for short, is a tool that allows you to perform CRUD operations on a database using a traditional programming language. These typically come in the form of a library or framework that you would use in your backend code. 

The primary benefit an ORM provides is that it maps your database records to in-memory objects. For example, in Go we might have a struct that we use in our code:
```go
type User struct {
 ID int
 Name string
 IsAdmin bool
}
```
This struct definition conveniently represents a database table called `users`, and an _instance_ of the struct represents a row in the table.
## Example: Using an ORM
Using an ORM we might be able to write simple code like this:
```go
user := User{
 ID: 10,
 Name: "Lane",
 IsAdmin: false,
}
// generates a SQL statement and runs it,
// creating a new record in the users table
db.Create(&user)
```
## Example: Using Straight SQL
Using straight SQL we typically need to write more code & handle things a bit more manually:
```sql
user := User{
    ID: 10,
    Name: "Lane",
    IsAdmin: false,
}

db.Exec("INSERT INTO users (id, name, is_admin) VALUES (?, ?, ?);",
    user.ID, user.Name, user.IsAdmin)
```
## Should You Use an ORM?
That depends: An ORM typically _trades control for simplicity_.

Using straight SQL you can take full advantage of the power of the SQL language. Using an ORM, you're limited by whatever functionality the ORM has. If you run into issues with a specific query, it can be harder to debug with an ORM because you have to dig through the framework's code & documentation to figure out how the underlying queries are being generated.

### Query Practice
```sql
SELECT  
  COUNT(*)
FROM users
WHERE
  country_code = 'US';
```
```sql
UPDATE users 
SET
  country_code = 'US'
WHERE 
  country_code = 'USA';
```
