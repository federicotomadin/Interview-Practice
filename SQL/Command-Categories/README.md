# SQL Command Categories

SQL commands are grouped into five categories depending on what they control: structure, data, queries, permissions, or transactions.

| Category | Full name | What it controls | Main commands |
|---|---|---|---|
| DDL | Data Definition Language | Structure (tables, indexes) | `CREATE`, `ALTER`, `DROP`, `TRUNCATE` |
| DML | Data Manipulation Language | Data inside tables | `INSERT`, `UPDATE`, `DELETE` |
| DQL | Data Query Language | Queries | `SELECT` |
| DCL | Data Control Language | Permissions and access | `GRANT`, `REVOKE` |
| TCL | Transaction Control Language | Transactions | `COMMIT`, `ROLLBACK`, `SAVEPOINT` |

---

## DDL — Data Definition Language

Defines and modifies the **structure** of the database: tables, indexes, schemas. These commands are usually auto-commit (they can't be undone with `ROLLBACK`).

```sql
CREATE TABLE Customers (
    Id INT PRIMARY KEY,
    Name NVARCHAR(100)
);
```

---

## DML — Data Manipulation Language

Manipulates the **data** inside existing tables: inserting, updating, or deleting rows.

```sql
INSERT INTO Customers (Id, Name) VALUES (1, 'John Doe');
```

---

## DQL — Data Query Language

Used exclusively to **query** data, without modifying it. It's sometimes grouped under DML, but it has its own category because it doesn't change the DB's state.

```sql
SELECT Id, Name FROM Customers WHERE Name LIKE 'John%';
```

---

## DCL — Data Control Language

Controls **permissions and access** to database objects: who can read, write, or administer what.

```sql
GRANT SELECT, INSERT ON Customers TO AppUser;
```

---

## TCL — Transaction Control Language

Controls **transactions**: grouping DML commands into a single atomic unit, committing them, or rolling them back.

```sql
BEGIN TRANSACTION;
    UPDATE Customers SET Name = 'John Smith' WHERE Id = 1;
COMMIT;
```
