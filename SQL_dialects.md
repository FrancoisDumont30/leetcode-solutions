# SQL dialects cheat sheet: Oracle, SQL Server, MySQL, PostgreSQL

"SQL" is the standard language, not a database engine. Oracle (PL/SQL), SQL Server (T-SQL), MySQL and PostgreSQL (PL/pgSQL) are engines, each with its own dialect. The basics (`SELECT`, `JOIN`, `WHERE`, `GROUP BY`, `COALESCE`, `CASE WHEN`) work everywhere. The differences are in the rest. The solutions in this repo are written for MySQL.

## Limit the number of rows

| Engine | Syntax |
|---|---|
| PostgreSQL, MySQL | `LIMIT n` |
| SQL Server | `SELECT TOP n ...`, or `ORDER BY ... OFFSET 0 ROWS FETCH NEXT n ROWS ONLY` (`FETCH` needs `ORDER BY` and `OFFSET`) |
| Oracle | `FETCH FIRST n ROWS ONLY` (12c+), `ROWNUM` before that |
| Standard | `FETCH FIRST n ROWS ONLY` (PostgreSQL, Oracle; SQL Server only spells it `FETCH NEXT` after `OFFSET`; not MySQL) |

## Concatenate text (columns of ONE row)

| Engine | Syntax |
|---|---|
| PostgreSQL, Oracle | `a \|\| b` |
| SQL Server | `a + b` or `CONCAT(a, b)` |
| MySQL | `CONCAT(a, b)` (`\|\|` is a logical OR unless `PIPES_AS_CONCAT` mode is on) |

## Aggregate text (same column across MANY rows)

| Engine | Function |
|---|---|
| PostgreSQL, SQL Server (2017+) | `STRING_AGG(col, ', ')` |
| MySQL | `GROUP_CONCAT(col SEPARATOR ', ')` |
| SQLite | `group_concat(col, ', ')` |
| Oracle | `LISTAGG(col, ', ') WITHIN GROUP (ORDER BY col)` |

## Concatenate vs aggregate

- Concatenate: glue several columns of one row. One row in, one row out.
- Aggregate: glue one column of several rows into one text. Many rows in, one row out (like `SUM` or `COUNT`, but for text).

```sql
-- Concatenate: one result per client
SELECT first_name || ' ' || last_name FROM clients;

-- Aggregate: one result per order
SELECT order_id, STRING_AGG(product, ', ') FROM order_lines GROUP BY order_id;
-- 12 | apples, pears, kiwis
```

## NULL handling and conditions

| Need | PostgreSQL | SQL Server | MySQL | Oracle |
|---|---|---|---|---|
| Portable null fallback | `COALESCE` | `COALESCE` | `COALESCE` | `COALESCE` |
| Engine-specific fallback | | `ISNULL` | `IFNULL` | `NVL` |
| Inline condition | `CASE WHEN` | `CASE WHEN`, `IIF` | `CASE WHEN`, `IF()` | `CASE WHEN` |

Oracle treats an empty string `''` as `NULL`. The other three do not. This is a classic migration trap.

## Dates

| Need | PostgreSQL | SQL Server | MySQL | Oracle |
|---|---|---|---|---|
| Now | `NOW()` | `GETDATE()` | `NOW()` | `SYSDATE` |
| Add a duration | `d + INTERVAL '1 day'` | `DATEADD(day, 1, d)` | `d + INTERVAL 1 DAY` | `d + 1`, `ADD_MONTHS(d, 1)` |
| Format | `TO_CHAR` | `FORMAT`, `CONVERT` | `DATE_FORMAT` | `TO_CHAR` |

`CURRENT_TIMESTAMP` is the standard way to get the current time and works on all four.

## Data types

| Topic | PostgreSQL | SQL Server | MySQL | Oracle |
|---|---|---|---|---|
| Text | `VARCHAR`, `TEXT` (no practical limit) | `VARCHAR`, `NVARCHAR` (Unicode) | `VARCHAR`, `TEXT` | `VARCHAR2`, `CLOB` |
| Numbers | `INT`, `BIGINT`, `NUMERIC` | `INT`, `BIGINT`, `DECIMAL` | `INT`, `BIGINT`, `DECIMAL` | mostly `NUMBER` |
| Boolean | `BOOLEAN` | `BIT` | `BOOLEAN` (alias of `TINYINT(1)`) | `BOOLEAN` column only in 23ai+; before, `NUMBER(1)` or `CHAR(1)` (BOOLEAN exists only in PL/SQL) |
| Date and time | `DATE`, `TIMESTAMP` | `DATE`, `DATETIME2`, `DATETIMEOFFSET` | `DATE`, `DATETIME`, `TIMESTAMP` | `DATE` (also stores the time), `TIMESTAMP` |
| Auto-increment | `SERIAL` or `IDENTITY` | `IDENTITY` | `AUTO_INCREMENT` | `IDENTITY` (12c+) or a sequence |
| JSON | `JSON`, `JSONB` | JSON functions on text (native `json` type in recent versions) | `JSON` | `JSON` (21c+) |
| UUID | `UUID` | `UNIQUEIDENTIFIER` | no native type (`CHAR(36)`, `BINARY(16)`) | `RAW(16)` |
| Arrays / composite types | arrays, composite types | no | no | object types, collections |

## Names and case

- PostgreSQL folds unquoted names to lowercase, Oracle to uppercase.
- Quoting a name: `"name"` (standard, PostgreSQL, Oracle; SQL Server accepts it too), `[name]` (SQL Server), `` `name` `` (MySQL).
- Text comparison is case-insensitive by default on SQL Server and MySQL (default collations), case-sensitive on PostgreSQL and Oracle.

## Server-side programming and upsert

| Topic | PostgreSQL | SQL Server | MySQL | Oracle |
|---|---|---|---|---|
| Procedural language | PL/pgSQL | T-SQL | stored procedures (more limited) | PL/SQL |
| Upsert | `INSERT ... ON CONFLICT`, `MERGE` (15+) | `MERGE` | `INSERT ... ON DUPLICATE KEY UPDATE` | `MERGE` |

## Sources

- https://sqlly.app/fr/sql-functions
- https://www.sql-workbench.eu/dbms_comparison.html
- https://en.wikipedia.org/wiki/Comparison_of_SQL_database_management_systems
- https://learn.microsoft.com/en-us/sql/t-sql/functions/string-agg-transact-sql

Some points (Oracle 23ai `BOOLEAN`, PostgreSQL 15 `MERGE`, case folding, `PIPES_AS_CONCAT`) come from general knowledge and vendor documentation, not only these pages. Check your engine version before relying on them.
