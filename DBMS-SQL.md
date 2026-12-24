# DBMS and SQL Basics

## 1. Database
A database is an organized collection of data that can be stored, accessed and managed.

## 2. DBMS
A Database Management System (DBMS) is software used to create, store, retrieve and manage data in databases.

Examples include MySQL, PostgreSQL and Oracle Database.

## 3. DBMS vs RDBMS
- DBMS is the general term for database-management software.
- RDBMS is a type of DBMS that organizes data in related tables and supports relationships using keys.

## 4. Table, row and column
- Table: Data organized in a structure.
- Row/record: One complete entry.
- Column/field: One attribute of the entries.

Example:

| id | name | age |
|---:|---|---:|
| 1 | Anu | 20 |
| 2 | Ravi | 21 |

## 5. Keys – introductory definitions
- Primary key: Identifies each row uniquely; cannot contain NULL values.
- Foreign key: Column(s) that reference a key in another or the same table.
- Candidate key: A minimal set of column(s) that can uniquely identify a row.
- Super key: Any set of column(s) that uniquely identifies a row.
- Alternate key: A candidate key not selected as the primary key.
- Composite key: A key made from more than one column.

## 6. What is SQL?
SQL (Structured Query Language) is used to define, query and manipulate data in relational databases.

## 7. SELECT
`SELECT` retrieves data from a table.

```sql
SELECT * FROM Student;
```

To select particular columns:
```sql
SELECT name, age
FROM Student;
```

## 8. SQL command categories
- DDL (Data Definition Language): Defines database structures. Examples: `CREATE`, `ALTER`, `DROP`.
- DML (Data Manipulation Language): Changes table data. Examples: `INSERT`, `UPDATE`, `DELETE`.
- DQL (Data Query Language): Retrieves data. Example: `SELECT`.
- DCL (Data Control Language): Controls permissions. Examples: `GRANT`, `REVOKE`.
- TCL (Transaction Control Language): Manages transactions. Examples: `COMMIT`, `ROLLBACK`.

## 9. CREATE
Creates a table.

```sql
CREATE TABLE Student (
    id INT,
    name VARCHAR(50),
    age INT
);
```

## 10. ALTER
Changes an existing table structure.

Add a column:
```sql
ALTER TABLE Student
ADD email VARCHAR(100);
```

Change a column definition (syntax varies by database):
```sql
ALTER TABLE Student
MODIFY name VARCHAR(100);
```

Drop a column:
```sql
ALTER TABLE Student
DROP COLUMN age;
```

**Note:** `MODIFY` is supported in MySQL and some other database systems; exact syntax differs across SQL products.

## 11. DROP
Removes a table definition and its data.

```sql
DROP TABLE Student;
```

## 12. INSERT
Adds records to a table.

```sql
INSERT INTO Student (id, name, age)
VALUES (1, 'Anu', 20);
```

Insert multiple rows:
```sql
INSERT INTO Student (id, name, age)
VALUES
(2, 'Ravi', 21),
(3, 'Meena', 22);
```

## 13. Important distinction
- `DROP TABLE`: Removes the table itself.
- `DELETE FROM Student`: Removes rows from the table; without a `WHERE` clause, all rows are deleted.
- `ALTER TABLE`: Changes the table structure.

## Practice
1. Which command creates a table?
2. Which command adds a column?
3. Which command retrieves rows?
4. Which command inserts a record?
5. What is the difference between a primary key and a foreign key?

### Answers
1. `CREATE`
2. `ALTER`
3. `SELECT`
4. `INSERT`
5. A primary key uniquely identifies rows in its own table; a foreign key references a key in another or the same table to represent a relationship.
