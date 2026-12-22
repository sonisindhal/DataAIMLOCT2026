# SQL Notes: Day 2

> Covers only what was discussed so far in Day 2. More will be added as the session continues.
> Every example below comes from the tutor's sample file (`session1.sql`), each with a short explanation of the query.
> In the sample file, `--` and `#` start a comment (a note that SQL ignores).
> Link to the recording - https://drive.google.com/file/d/1HfUH88Cmg8f7jBuehwWGNfJml5TAE2Ub/view?usp=drive_link

---

## 1. What is a Database?

A **database** is where we store all our data.

There are three types of data:

| Type | Meaning |
|---|---|
| **Structured** | Data that follows a fixed structure, usually **rows and columns** (a table) |
| **Semi-structured** | Has some organisation but no strict table shape (e.g. JSON) |
| **Unstructured** | No structure at all (e.g. images, videos, free text) |

We mostly work with **structured data**. Structured data can live in files, on the cloud, and so on, but the usual form is a **tabular structure** (rows and columns). That is why we use a database to store it.

> **In plain words:** think of a database as a very organised Excel workbook. Each sheet is a table, each row is one record, and each column is one kind of detail about that record.

### MySQL Workbench

**Workbench** is an interactive tool we use to access and work with the data in the database. We type SQL commands in it and see the results.

---

## 2. Schema

A **schema** is the predefined structure of a database. It describes how the data is organised. A schema contains these objects:

| Object | Definition |
|---|---|
| **Table** | Where the data actually sits, in rows and columns. |
| **View** | A saved `SELECT` query that behaves like a virtual table. It stores no data of its own. |
| **Stored procedure** | A saved block of SQL statements you can run again by name (it can do things like insert or update). |
| **Function** | A saved piece of logic that takes input and **returns a value**, which you can use inside a query. |

> **In plain words:** a table is the filing cabinet. A view is a window that shows only part of the cabinet. A stored procedure is a recipe card you can reuse. A function is a calculator button that gives you one answer back.

(The table-creation example is in section 5.2.)

---

## 3. SQL Server, Database, DBMS and SQL

- **Server:** the computer (the hardware: CPU, memory, disk) that runs the database software and holds all our data. Here it is our **own computer**, so it is a **local server**.
- **Database:** a dedicated area inside the server that is set aside for the data we store.
- **DBMS (Database Management System):** the software that creates, stores and manages databases. MySQL is a DBMS. We use SQL to talk to it, and Workbench is the tool we use to work with it.
- **SQL (Structured Query Language):** the language we use to talk to the database.

> **In plain words:** the server is the whole building, and a database is one room in the building that is reserved for your data.

---

## 4. SQL Commands (DDL, DQL, DML, DCL, TCL)

| Command type | Full form | What it does | Commands | Example |
|---|---|---|---|---|
| **DDL** | Data Definition Language | Defines or changes the **structure** of the database, i.e. tables and columns. | `CREATE`, `ALTER`, `DROP`, `TRUNCATE` | `CREATE TABLE t (id INT);` |
| **DQL** | Data Query Language | **Reads** the data stored in the database. | `SELECT` | `SELECT * FROM t;` |
| **DML** | Data Manipulation Language | **Changes the data** inside tables by adding, modifying or removing rows. | `INSERT`, `UPDATE`, `DELETE` | `INSERT INTO t VALUES (1);` |
| **DCL** | Data Control Language | Defines **roles and access**: who can see or do what with the data. | `GRANT`, `REVOKE` | `GRANT SELECT ON t TO user1;` |
| **TCL** | Transaction Control Language | Manages the changes made by DML. If something goes wrong, or after multiple changes, we can **undo or save** them. | `COMMIT`, `ROLLBACK` | `ROLLBACK;` |

> **In plain words:** DDL builds the shelves. DML puts things on the shelves and takes them off. DQL looks at what's on the shelves. DCL decides who gets the key. TCL is the Undo and Save buttons.

**A note on DML.** When we want to put new data into a database, we use DML. Adding a new *column* is a change to the structure, so it is done with `ALTER`, which is **DDL**.

---

## 5. Basic Commands

### 5.1 `CREATE DATABASE`: make a new database

```sql
CREATE DATABASE company_db;
```

**What it does:** creates a new, empty database called `company_db`. Everything else in these notes lives inside it.

The sample file also has this line (commented out):

```sql
USE company_db;
```

**What it does:** tells MySQL "from now on, work inside `company_db`". After this you can write `test_table` instead of `company_db.test_table`. The file doesn't use it and writes `company_db.` in front of every table name instead.

### 5.2 `CREATE TABLE`: make a new table inside the database

```sql
CREATE TABLE company_db.test_table (
  id INT,
  name VARCHAR(100)
);
```

**What it does:** creates an empty table `test_table` in `company_db` with two columns.
- `id INT`: a whole number.
- `name VARCHAR(100)`: text of up to 100 characters.

### 5.3 `SELECT`: read data

```sql
SELECT id FROM company_db.test_table;
```

**What it does:** shows only the `id` column of every row.

```sql
SELECT * FROM company_db.test_table;
```

**What it does:** `*` means "all columns", so this shows the whole table. Right after `CREATE TABLE` it returns no rows, because the table is still empty.

### 5.4 `INSERT`: add data to the table

```sql
INSERT INTO company_db.test_table (id, name)
VALUES
(1, 'Alice'),
(2, 'Bob'),
(3, 'Charlie');
```

**What it does:** adds three rows in one statement. The column list `(id, name)` says which columns we are filling, and each pair in `VALUES` is one row. Text goes in single quotes, numbers don't.

Result of `SELECT * FROM company_db.test_table;`

| id | name |
|---|---|
| 1 | Alice |
| 2 | Bob |
| 3 | Charlie |

The sample file then tries two more inserts to show how MySQL treats the data types:

```sql
INSERT INTO company_db.test_table (id, name)
VALUES (5, 5);
```

**What it does:** the number `5` goes into `name`, which is a text column. MySQL accepts it and stores it as the text `'5'`. The row is `5 | 5`.

```sql
INSERT INTO company_db.test_table (id, name)
VALUES ('joey', 5);
```

**What it does:** this one gives an **error**. The `id` column was created as an integer (`INT`), which means it only accepts numbers. Here we are putting the text `'joey'` into it, and a text value is not a number, so MySQL refuses it (Error 1366: Incorrect integer value).

So the rule is: **whatever data type you give a column, only that kind of value can go into it.** A number column takes numbers, and a text column takes text.

### 5.5 `ALTER TABLE`: change the structure of an existing table

```sql
ALTER TABLE company_db.test_table
ADD Email varchar(255);
```

**What it does:** adds a new column `Email` (text up to 255 characters) to the existing table. Existing rows get `NULL` in it, because no value was given.

```sql
ALTER TABLE company_db.test_table
RENAME COLUMN Email TO email_id;
```

**What it does:** renames the column `Email` to `email_id`. The data in it is unchanged.

After both commands the table has the columns `id`, `name`, `email_id`.

---

## 6. Normalization and Denormalization

**Denormalization:** storing all the data in **one big table**. It leads to a lot of **duplication**.

Example: sales data and customer data in one table. A customer can buy many items, many times, so the customer's details get repeated on every row:

| customer_name | customer_city | item | price |
|---|---|---|---|
| Joey | Texas | Laptop | 900 |
| Joey | Texas | Mouse | 20 |
| Joey | Texas | Keyboard | 45 |
| Jim | New York | Laptop | 900 |

Joey's name and city are stored three times.

**Normalization** is the fix: split the data into **different tables** (for example `customers` and `sales`) so each fact is stored only once, and link the tables together. This removes duplication and keeps the data easier to maintain.

To link the tables and keep them correct, we use **constraints**.

> **In plain words:** instead of writing your full name and address on every receipt, you keep one contact card and write only "see card #7" on each receipt.

---

## 7. Constraints

**Constraints** are the **rules for inserting data into a table**. The database refuses any data that breaks a rule.

| Constraint | Definition | Example |
|---|---|---|
| **PRIMARY KEY** | The **unique identification** of each row in a table. | `ID` in `Persons`: every person has their own ID, and no two people share one. |
| **FOREIGN KEY** | An ID in the **child table** that points to the unique ID (primary key) of the other table. | `PersonID` in `Orders` points to `ID` in `Persons`, so every order belongs to a real person. |
| **UNIQUE** | Every value in the column must be different, like our **SSN**. Each person has their own SSN, so no two people can have the same one. | An `SSN` column: if one person already has that SSN, it can't be inserted again. |
| **NOT NULL** | The value **should not be empty (null)**. It must always be filled in. | `LastName` in `Persons`: a row can't be added without a last name. |
| **CHECK** | The value must pass a condition. | `Age >= 18` in `employee`: an age of 17 is rejected. |
| **DEFAULT** | If no value is given, a ready-made value is filled in automatically. | `city` in `employee` defaults to `'new york'` when no city is given. |

### 7.1 `NOT NULL` and `UNIQUE`

```sql
DROP TABLE IF EXISTS company_db.Persons;
```

**What it does:** deletes the table `Persons` if it exists, and does nothing if it doesn't. It lets us re-run the script without an error.

```sql
CREATE TABLE company_db.Persons (
    ID int NOT NULL UNIQUE,
    LastName varchar(255) NOT NULL,
    FirstName varchar(255),
    Age int
);

SELECT * FROM company_db.Persons;
```

**What it does:** creates `Persons` with these rules:
- `ID` must have a value (`NOT NULL`) and must be different in every row (`UNIQUE`).
- `LastName` must have a value.
- `FirstName` and `Age` are optional, so they can be `NULL`.

The `SELECT` then shows the table, which is empty at this point.

```sql
INSERT INTO company_db.Persons (ID, LastName, FirstName, Age)
VALUES (1, 'Smith', 'John', 30);

INSERT INTO company_db.Persons (ID, LastName, FirstName, Age)
VALUES (2, 'Doe', NULL, NULL);  -- NULLs allowed for FirstName and Age
```

**What it does:** both inserts work. The first adds a normal row, and the second works because `FirstName` and `Age` are allowed to be empty.

```sql
-- This will FAIL because ID = 1 already exists
INSERT INTO company_db.Persons (ID, LastName, FirstName, Age)
VALUES (1, 'Brown', 'Charlie', 25);
```

**What it does:** this gives an **error** because John Smith already has `ID = 1`, so that ID can't be given to somebody else. The `ID` column is `UNIQUE`, so ID 1 belongs to John only (Error 1062: Duplicate entry '1').

```sql
-- This will FAIL because LastName is NOT NULL
INSERT INTO company_db.Persons (ID, LastName, FirstName, Age)
VALUES (3, null, 'Alice', 28);
```

**What it does:** this one also gives an **error**. When we created the table we said `LastName` should not be null, and here we are inserting `NULL` into it, so the command fails (Error 1048: Column 'LastName' cannot be null).

Table after the successful inserts:

| ID | LastName | FirstName | Age |
|---|---|---|---|
| 1 | Smith | John | 30 |
| 2 | Doe | NULL | NULL |

### 7.2 `PRIMARY KEY` and `FOREIGN KEY`

These two work as a pair. A primary key identifies a row in one table, and a foreign key in another table points to it. This is how the tables we split apart (see section 6) stay linked. Before the commands, here is why the links matter.

#### 7.2.1 Star schema and snowflake schema

**Star schema:** one **central table** connected directly to several surrounding tables. Drawn on paper it looks like a star.

Here is a star schema built around our database. The central table is `Orders`, and `Persons`, `Products` and `Stores` are the tables around it. (`Products` and `Stores` are made-up tables for this picture. They are not in the tutor's file.)

```text
                      +------------------+
                      |     Persons      |
                      |     ID (PK)      |
                      +------------------+
                               ^ PersonID (FK)
                      +------------------+
                      |      Orders      |
+------------------+  |   OrderID (PK)   |
|     Products     |  |  PersonID (FK)   |  +------------------+
|  ProductID (PK)  |<-|  ProductID (FK)  |  |      Stores      |
+------------------+  |   StoreID (FK)   |->|   StoreID (PK)   |
                      +------------------+  +------------------+
```

Each outer table has its own **primary key** (PK). The central table `Orders` holds a **foreign key** (FK) for each one, and that is what connects them.

**Snowflake schema:** the same idea, but the outer tables are split further, so they have **their own child tables**, and those can have more. The branches spread out like a snowflake.

```text
                       +-----------+
                 +---->|  Persons  |
                 |     +-----------+
                 |
+----------+     |     +-----------+     +--------------+
|  Orders  |-----+---->|  Products |---->|  Categories  |
+----------+     |     +-----------+     +--------------+
                 |
                 |     +-----------+     +--------------+
                 +---->|   Stores  |---->|    Cities    |
                       +-----------+     +--------------+
```

Here `Products` points to a `Categories` table, and `Stores` points to a `Cities` table. In the star, the product's category name sat inside `Products` and was repeated on every product row. In the snowflake, it is stored once in `Categories`.

| | Star schema | Snowflake schema |
|---|---|---|
| Shape | The central table links straight to each outer table. | Outer tables link on to further tables. |
| Duplication | Some repeated values (e.g. a category name on many products). | Less, because each fact is stored once. |
| Queries | Fewer tables to join, so simpler. | More tables to join. |

> **A note on the wording:** in data-warehouse language the central table is called the **fact table** and the outer tables are **dimension tables**. The foreign keys sit in the central table and point out to the outer tables. So in the parent and child terms below, the central table is the *child* and the outer tables are the *parents*.

#### 7.2.2 `PRIMARY KEY`

A primary key is what we define in a table to **uniquely identify each row**. It is never empty and never repeated. `Persons` uses `ID` as its primary key. We can add it to an existing table:

```sql
ALTER TABLE company_db.Persons
ADD PRIMARY KEY (ID);
```

**What it does:** makes `ID` the primary key of the existing table. Every row can now be identified by its `ID`, which is never empty and never repeated.

```sql
ALTER TABLE company_db.Persons
DROP PRIMARY KEY;
```

**What it does:** removes the primary key from `Persons` (the column and its data stay).

```sql
ALTER TABLE company_db.Persons
ADD CONSTRAINT PK_Person PRIMARY KEY (ID);
```

**What it does:** adds the primary key again, but this time with a **name**, `PK_Person`. A named constraint is easier to find and drop later.

#### 7.2.3 From primary key to `FOREIGN KEY`

When a table's primary key is used in **another table** to point back to it, that column in the other table is called a **foreign key**.

| | Parent table | Child table |
|---|---|---|
| Also called | **Referenced** table | **Referencing** table |
| Holds | The **primary key** | The **foreign key** |
| In our example | `Persons` (column `ID`) | `Orders` (column `PersonID`) |

The child table refers to the parent table. Here is what that looks like with real rows:

```text
PERSONS  (parent / referenced table)        ORDERS  (child / referencing table)
+----+----------+                           +---------+------------+----------+
| ID | LastName |                           | OrderID | OrderDate  | PersonID |
|(PK)|          |                           |  (PK)   |            |   (FK)   |
+----+----------+                           +---------+------------+----------+
| 1  | Smith    | <-------------------------| 1001    | 2024-06-10 | 1        |
| 2  | Doe      |
+----+----------+
```

Order 1001 has `PersonID = 1`, so it points to the row with `ID = 1` in `Persons`: John Smith. The value in the foreign key column must already exist in the parent's primary key column.

The commands from the tutor's file are below.

```sql
CREATE TABLE company_db.Orders (
    OrderID INT PRIMARY KEY,
    OrderDate DATE,
    PersonID INT,
    FOREIGN KEY (PersonID) REFERENCES Persons(ID)
        ON DELETE RESTRICT
        ON UPDATE CASCADE
);
```

**What it does:** creates `Orders` where each order belongs to a person.
- `OrderID` is the primary key of `Orders`.
- `FOREIGN KEY (PersonID) REFERENCES Persons(ID)`: `PersonID` may only hold an `ID` that exists in `Persons`.
- `FOREIGN KEY (PersonID) REFERENCES Persons(ID)` also links the two tables, so the two options below say what should happen to the child table (`Orders`) when something changes in the parent table (`Persons`).

**`ON DELETE RESTRICT`** controls what happens when we **delete** a row from the parent table.
- `RESTRICT` means "not allowed". The database **blocks the delete** if any row in the child table still points to it.
- Here, a person can't be deleted from `Persons` while they still have orders in `Orders`. We first have to remove their orders, and only then can we delete the person.
- This protects the data. It stops orders being left behind that belong to nobody.

**`ON UPDATE CASCADE`** controls what happens when we **change** the primary key value in the parent table.
- `CASCADE` means "pass it down". The change is **copied automatically** to every linked row in the child table.
- Here, if a person's `ID` changes in `Persons`, the `PersonID` in all their orders changes to the new value too. We don't have to update `Orders` ourselves.
- This keeps the link between the two tables correct.

We write these two options when we **create the table**, as part of the foreign key. After that, the database enforces them every time the parent table changes. Both are shown in action by the `DELETE` and `UPDATE` commands below.

```sql
INSERT INTO company_db.Orders (OrderID, OrderDate, PersonID)
VALUES (1001, '2024-06-10', 1);

SELECT * FROM company_db.Orders;
SELECT * FROM company_db.persons;
```

**What it does:** the insert adds an order for person 1. It works because person 1 exists in `Persons`. The two `SELECT` commands then show both tables so we can see the link.

Result of `SELECT * FROM company_db.Orders;` (child)

| OrderID | OrderDate | PersonID |
|---|---|---|
| 1001 | 2024-06-10 | 1 |

Result of `SELECT * FROM company_db.persons;` (parent)

| ID | LastName | FirstName | Age |
|---|---|---|---|
| 1 | Smith | John | 30 |
| 2 | Doe | NULL | NULL |

Order 1001 has `PersonID = 1`, which is the `ID` of John Smith in the parent table.

```sql
INSERT INTO company_db.Orders (OrderID, OrderDate, PersonID)
VALUES (1002, '2024-06-11', 999);  -- PersonID 999 doesn't exist
```

**What it does:** fails. There is no person 999 in the parent table (Error 1452: a foreign key constraint fails).

```sql
DELETE FROM company_db.Persons WHERE ID = 1;
```

**What it does:** tries to delete John Smith from the parent table. It **fails** because of `ON DELETE RESTRICT`: order 1001 still points to him (Error 1451).

```sql
UPDATE company_db.Persons SET ID = 4 WHERE ID = 1;
```

**What it does:** changes John's `ID` from 1 to 4. It **works** because of `ON UPDATE CASCADE`, and the order follows him automatically:

| Persons.ID | LastName |
|---|---|
| 2 | Doe |
| 4 | Smith |

| OrderID | OrderDate | PersonID |
|---|---|---|
| 1001 | 2024-06-10 | 4 |

> **In plain words:** an order has to belong to a real customer. The database won't accept an order for a customer who isn't in the customer list, and it won't let you remove a customer who still has orders.

#### 7.2.4 Composite primary key

A primary key can also be made from **more than one column together**. This is called a **composite primary key**. Each column on its own may repeat, but the **combination** of the columns must be unique.

### 7.3 `CHECK` and `DEFAULT`

**`CHECK`** is a constraint that sets a **condition** a value must satisfy **before** the data is added to the table. If the value passes the condition, the row is inserted. If it doesn't, the database rejects it.
- Example: `Age >= 18`. Only rows with an age of 18 or more go into the table, and anything under 18 is rejected.
- The condition can be about other things too, for example a marital status column that only accepts `'married'` or `'unmarried'`.

**`DEFAULT`** is the value the database fills in **when no value is provided** for that column.
- Think of a form with many fields where a few fields already have a value filled in. If you leave them alone, the pre-filled value is used.
- A table works the same way. Here the default is `New York`, so if someone leaves the `city` column empty, `New York` goes into the table.

```sql
CREATE TABLE company_db.employee (
    ID int NOT NULL,
    LastName varchar(255) NOT NULL,
    FirstName varchar(255),
    Age int CHECK (Age >= 18),
    city varchar(255) DEFAULT 'new york'
);

SELECT * FROM company_db.employee;

INSERT INTO company_db.employee (ID, LastName, FirstName, Age, city)
VALUES (1, 'joey', 'tribiani', 19, 'texas');

INSERT INTO company_db.employee (ID, LastName, FirstName, Age)
VALUES (2, 'jim', 'halpert', 22);

INSERT INTO company_db.employee (ID, LastName, FirstName, Age)
VALUES (2, 'chandler', 'bing', 17);
```

**What the commands do:**
- **`CREATE TABLE`** creates `employee` with two rules: `CHECK (Age >= 18)` on `Age`, and `DEFAULT 'new york'` on `city`. The `SELECT` shows the table, which is empty at this point.
- **Joey Tribiani** is inserted with age 19 and city `texas`. The age passes the check, and since a city is given, the default is not used.
- **Jim Halpert** is inserted with age 22 and **no city**. The `city` column is left out of the insert, so `DEFAULT` puts `new york` in the table automatically.
- **Chandler Bing is not accepted.** His age is 17, which fails the rule `Age >= 18`, so the database rejects the row (Error 3819: Check constraint is violated). Nothing is added to the table for him.

Table after the inserts:

| ID | LastName | FirstName | Age | city |
|---|---|---|---|---|
| 1 | joey | tribiani | 19 | texas |
| 2 | jim | halpert | 22 | new york |

### P.S. Finding the constraints on a table (a side note)

This is slightly outside what we have covered, since it is about looking inside the schema itself. The tutor showed it in the sample file.

```sql
SELECT CONSTRAINT_NAME
FROM information_schema.TABLE_CONSTRAINTS
WHERE TABLE_SCHEMA = 'sakila'
AND TABLE_NAME = 'actor';
-- AND CONSTRAINT_TYPE = 'PRIMARY KEY';
```

**What it does:** `information_schema` is MySQL's own catalogue of everything in the server. This query asks it for the names of all constraints on the table `actor` in the `sakila` database (the sample database from setup). The last line is commented out; if you switch it on, it only shows primary keys. Change `'sakila'` and `'actor'` to `'company_db'` and `'Persons'` to check our own table.

---

## 8. `DELETE`, `TRUNCATE` and `DROP`

All three remove something, but they remove different amounts.

| Command | Type | What it removes | The table itself |
|---|---|---|---|
| **`DELETE`** | DML | A particular record (row), chosen with `WHERE` | Stays, with its other rows |
| **`TRUNCATE`** | DDL | **All the data** in the table | Stays, with its columns (structure) |
| **`DROP`** | DDL | The **whole table** (or the whole database) | Gone |

### 8.1 `DELETE`: remove a particular record

`DELETE` is used to explicitly delete a particular record. We use `WHERE` to say which one.

```sql
SELECT * FROM company_db.test_table;

SELECT * FROM company_db.test_table WHERE id = 1;

SET SQL_SAFE_UPDATES = 0;

DELETE FROM company_db.test_table WHERE id = 1;
```

**What the commands do:**
- The first `SELECT` shows the whole table. The second `SELECT ... WHERE id = 1` shows only the row we are about to delete, so we can check it is the right one first.
- `SET SQL_SAFE_UPDATES = 0;` turns off Workbench's **safe update mode**. In that mode Workbench refuses a `DELETE` (or `UPDATE`) unless the `WHERE` uses a key column, and `id` in `test_table` is not a key. Setting it to `0` allows the delete.
- `DELETE FROM ... WHERE id = 1` removes only the row with `id = 1` (Alice). The other rows stay.

Table after the delete:

| id | name | email_id |
|---|---|---|
| 2 | Bob | NULL |
| 3 | Charlie | NULL |
| 5 | 5 | NULL |

> Without a `WHERE`, `DELETE FROM company_db.test_table;` would delete every row, so always check the `WHERE` first.

**P.S. `SET SQL_SAFE_UPDATES`**

```sql
SET SQL_SAFE_UPDATES = 0;   -- safe mode OFF
SET SQL_SAFE_UPDATES = 1;   -- safe mode ON
```

It is a switch that decides whether we are allowed to make risky changes to the data.
- **`0` (off):** we can run `UPDATE` and `DELETE` freely, as we did above. This is fine on our own practice database.
- **`1` (on):** the database blocks risky `UPDATE` and `DELETE` commands, so the data can't be changed by accident.
- **In production** (the live database that real users and systems depend on), we keep it at **`1`**. Nobody should be able to tamper with the data by mistake.

Two details to keep in mind:
- Safe mode doesn't block every change. It blocks an `UPDATE` or `DELETE` whose `WHERE` doesn't use a key column, or that has no `WHERE` at all. A normal `INSERT` is not affected, and neither is a `DELETE` that uses a key such as `WHERE ID = 1`.
- It is a safety net against slips, not security. Controlling **who** is allowed to change data is the job of DCL (`GRANT` and `REVOKE`).

### 8.2 `TRUNCATE`: clean up all the data

`TRUNCATE` removes **all the data** from the table, but **keeps the table and its columns** (the structure).

```sql
SELECT * FROM company_db.employee;

TRUNCATE TABLE company_db.employee;
```

**What the commands do:**
- The `SELECT` shows the rows in `employee` before the truncate: Joey and Jim.
- `TRUNCATE TABLE` clears every row. The table is still there with its columns `ID`, `LastName`, `FirstName`, `Age` and `city`, and the `CHECK` and `DEFAULT` rules, but it is now empty. Running `SELECT * FROM company_db.employee;` again returns no rows.

### 8.3 `DROP TABLE`: delete the table itself

`DROP TABLE` deletes the **table itself** from the database: the data and the structure.

```sql
DROP TABLE company_db.test_table;
DROP TABLE company_db.employee;
```

**What it does:** removes `test_table` and `employee` completely. After this, selecting from them gives an error because the tables no longer exist.

#### Always drop the child table before the parent table

Tables linked by a foreign key must be dropped in the right order: **child first, then parent**. The child (`Orders`) points to the parent (`Persons`), so the parent can't be removed while the child still depends on it. MySQL refuses with an error (Error 3730: Cannot drop table referenced by a foreign key constraint).

```sql
DROP TABLE company_db.Orders;    -- child first
DROP TABLE company_db.Persons;   -- then the parent
```

**What it does:** drops `Orders` (child) first, and then `Persons` (parent).

> The tutor's file writes these two lines the other way round (`persons` first, then `Orders`). With the foreign key in place that order gives the error above, so the child-first order here is the one that works.

### 8.4 `DROP DATABASE`: delete the whole database

When we want to remove the **whole database**, we use `DROP DATABASE`.

```sql
DROP DATABASE company_db;
```

**What it does:** deletes `company_db` and **everything inside it** (all its tables and data). We use it at the end to clean up. It can't be undone, so be sure which database you are dropping.

---

*End of Day 2 so far. Add the next topics below as the session continues.*
