# SQL dialects cheat sheet: Oracle, SQL Server, MySQL, PostgreSQL, SQLite

"SQL" is the standard language, not a database engine. Oracle (PL/SQL), SQL Server (T-SQL), MySQL, PostgreSQL (PL/pgSQL) and SQLite are engines, each with its own dialect. The basics (`SELECT`, `JOIN`, `WHERE`, `GROUP BY`, `COALESCE`, `CASE WHEN`) work everywhere. The differences are in the rest. The solutions in this repo are written for MySQL.

Conventions: `d` is a date, `s` a string, `x` a number, `c` a condition. Versions are the first one that has the feature. "Tested" means run on PostgreSQL 16.2 and SQLite 3.37.2 while writing; the other engines come from vendor docs and were not run (see the last section).

## Contents

1. Limit and paging
2. Concatenate and aggregate text
3. NULL handling and conditions (CASE, IIF, DECODE, COALESCE, NULLIF, GREATEST)
4. Math (modulo, integer division, rounding, power)
5. Strings (length, substring, trim, replace, position, pad, split)
6. Regex and pattern matching
7. Dates (current, add, diff, extract, truncate, format, parse)
8. Casting
9. Window functions
10. CTE and recursive CTE
11. Upsert, update with join, RETURNING
12. Top-N per group
13. Case-insensitive comparison
14. Pivot and unpivot
15. JSON basics
16. Set operations and NULL-safe equality
17. Data types, names and case, server-side programming
18. Comments
19. Sources and caveats

## 1. Limit and paging

| Engine | First n rows | Skip m, take n |
|---|---|---|
| PostgreSQL | `LIMIT n` | `LIMIT n OFFSET m` |
| MySQL, SQLite | `LIMIT n` | `LIMIT n OFFSET m` (MySQL also `LIMIT m, n`) |
| SQL Server | `SELECT TOP n ...`, or `ORDER BY ... OFFSET 0 ROWS FETCH NEXT n ROWS ONLY` (`FETCH` needs `ORDER BY` and `OFFSET`) | `ORDER BY ... OFFSET m ROWS FETCH NEXT n ROWS ONLY` (2012+) |
| Oracle | `FETCH FIRST n ROWS ONLY` (12c+), `ROWNUM <= n` before that | `OFFSET m ROWS FETCH NEXT n ROWS ONLY` (12c+) |
| Standard | `FETCH FIRST n ROWS ONLY` (PostgreSQL, Oracle; SQL Server only spells it `FETCH NEXT` after `OFFSET`; not MySQL) | |

Oracle before 23ai needs `FROM DUAL` for a `SELECT` without a table. The other engines do not (MySQL accepts `DUAL` too).

## 2. Concatenate and aggregate text

### Concatenate (columns of ONE row)

| Engine | Syntax |
|---|---|
| PostgreSQL, Oracle, SQLite | `a \|\| b` |
| SQL Server | `a + b` or `CONCAT(a, b)` (`a + NULL` is NULL) |
| MySQL | `CONCAT(a, b)` (`\|\|` is a logical OR unless `PIPES_AS_CONCAT` mode is on) |

NULL trap: `a || b` gives NULL if one side is NULL (PostgreSQL, SQLite), but Oracle treats NULL as `''`. `CONCAT()` ignores NULL on PostgreSQL, SQL Server and Oracle, and returns NULL on MySQL. `CONCAT_WS(sep, a, b)` skips NULLs on PostgreSQL, SQL Server (2017+), MySQL and SQLite (3.44+); Oracle has none.

### Aggregate (same column across MANY rows)

| Engine | Function |
|---|---|
| PostgreSQL | `STRING_AGG(col, ', ' ORDER BY col)` |
| SQL Server (2017+) | `STRING_AGG(col, ', ') WITHIN GROUP (ORDER BY col)` |
| MySQL | `GROUP_CONCAT(col ORDER BY col SEPARATOR ', ')` |
| SQLite | `group_concat(col, ', ')` (order not guaranteed; 3.44+ accepts `ORDER BY` inside) |
| Oracle | `LISTAGG(col, ', ') WITHIN GROUP (ORDER BY col)` |

### Concatenate vs aggregate

- Concatenate: glue several columns of one row. One row in, one row out.
- Aggregate: glue one column of several rows into one text. Many rows in, one row out (like `SUM` or `COUNT`, but for text).

```sql
-- Concatenate: one result per client
SELECT first_name || ' ' || last_name FROM clients;

-- Aggregate: one result per order
SELECT order_id, STRING_AGG(product, ', ') FROM order_lines GROUP BY order_id;
-- 12 | apples, pears, kiwis
```

## 3. NULL handling and conditions

| Need | PostgreSQL | SQL Server | MySQL | Oracle | SQLite |
|---|---|---|---|---|---|
| Multi-branch condition | `CASE WHEN c THEN a ELSE b END` | same | same | same | same |
| Simple CASE | `CASE x WHEN 1 THEN 'a' WHEN 2 THEN 'b' ELSE 'z' END` | same | same | same | same |
| Inline if / else | `CASE` only | `IIF(c, a, b)` (2012+) | `IF(c, a, b)` | `CASE`, or `DECODE(x, 1, 'a', 2, 'b', 'z')` | `iif(c, a, b)` (3.32+) |
| Portable null fallback | `COALESCE(a, b, ...)` | same | same | same | same |
| Engine-specific fallback | | `ISNULL(a, b)` | `IFNULL(a, b)` | `NVL(a, b)` | `IFNULL(a, b)` |
| Different value if null / not null | `CASE` | `CASE` | `IF(a IS NULL, x, y)` | `NVL2(a, not_null_val, null_val)` | `CASE` |
| Null if equal | `NULLIF(a, b)` | same | same | same | same |
| Biggest / smallest of several values | `GREATEST(a, b)`, `LEAST(a, b)` | same (2022+) | same | same | `max(a, b)`, `min(a, b)` (scalar form, two or more args) |

- `NULLIF(x, 0)` is the standard way to avoid a division by zero: `a / NULLIF(b, 0)`.
- `ISNULL` on SQL Server takes the type of its first argument (can truncate); `COALESCE` takes the highest-precedence type.
- `DECODE` on Oracle treats two NULLs as equal, unlike `CASE x WHEN NULL`, which never matches.
- `GREATEST`/`LEAST` with a NULL argument: PostgreSQL ignores the NULLs, MySQL and Oracle return NULL, SQLite `max(a, b)` returns NULL.
- Oracle treats an empty string `''` as `NULL`. The other four do not. This is a classic migration trap.

## 4. Math

| Need | PostgreSQL | SQL Server | MySQL | Oracle | SQLite |
|---|---|---|---|---|---|
| Modulo | `x % y`, `MOD(x, y)` | `x % y` (no `MOD`) | `x % y`, `MOD(x, y)` | `MOD(x, y)` (no `%`) | `x % y` |
| Integer division | `7 / 2` = 3 (int / int), `DIV(7, 2)` | `7 / 2` = 3 (int / int) | `7 DIV 2` = 3 (`7 / 2` = 3.5000) | `TRUNC(7 / 2)` (`7 / 2` = 3.5) | `7 / 2` = 3 (int / int) |
| Force decimal division | `7 / 2.0` or `7::numeric / 2` | `7 / 2.0` | `7 / 2` | `7 / 2` | `7 / 2.0` |
| Round | `ROUND(x, n)` | `ROUND(x, n)` | `ROUND(x, n)` | `ROUND(x, n)` | `round(x, n)` |
| Truncate (no rounding) | `TRUNC(x, n)` | `ROUND(x, n, 1)` | `TRUNCATE(x, n)` | `TRUNC(x, n)` | not built in |
| Ceiling | `CEIL(x)`, `CEILING(x)` | `CEILING(x)` | `CEIL(x)`, `CEILING(x)` | `CEIL(x)` | `ceil(x)` (needs math functions, see below) |
| Floor | `FLOOR(x)` | `FLOOR(x)` | `FLOOR(x)` | `FLOOR(x)` | `floor(x)` (needs math functions) |
| Absolute value | `ABS(x)` | `ABS(x)` | `ABS(x)` | `ABS(x)` | `abs(x)` |
| Power | `POWER(x, y)`, `x ^ y` | `POWER(x, y)` | `POWER(x, y)`, `POW` | `POWER(x, y)` | `pow(x, y)` (needs math functions) |
| Square root | `SQRT(x)` | `SQRT(x)` | `SQRT(x)` | `SQRT(x)` | `sqrt(x)` (needs math functions) |
| Sign | `SIGN(x)` | `SIGN(x)` | `SIGN(x)` | `SIGN(x)` | `sign(x)` (needs math functions) |
| Random | `random()` (0 to 1) | `RAND()` | `RAND()` | `DBMS_RANDOM.VALUE` | `random()` (big integer) |

- Integer division is the classic LeetCode trap: `1 / 2` is 0 on PostgreSQL, SQL Server and SQLite, 0.5 on MySQL and Oracle.
- Modulo by zero: PostgreSQL and SQL Server raise an error, MySQL and SQLite return NULL, Oracle returns the dividend.
- Negative operands: `-7 % 3` is -1 on PostgreSQL, SQL Server, MySQL and SQLite; `MOD(-7, 3)` is -1 on Oracle too. The result takes the sign of the dividend. For a positive result: `((x % n) + n) % n`.
- SQLite's `ceil`, `floor`, `pow`, `sqrt`, `sign` exist only if SQLite was compiled with the math functions option (default in the sqlite3 shell since 3.35, not guaranteed in every library). Fallback: `CAST(x AS INTEGER)` truncates toward zero.
- `ROUND` on a half value: exact types (`NUMERIC`, `DECIMAL`) round half away from zero everywhere. Floating types (`double precision`, `FLOAT`) can round half to even (PostgreSQL does). Use `NUMERIC`/`DECIMAL` when it matters.

## 5. Strings

| Need | PostgreSQL | SQL Server | MySQL | Oracle | SQLite |
|---|---|---|---|---|---|
| Length in characters | `LENGTH(s)`, `CHAR_LENGTH(s)` | `LEN(s)` (ignores trailing spaces) | `CHAR_LENGTH(s)` (`LENGTH` = bytes) | `LENGTH(s)` | `length(s)` |
| Length in bytes | `OCTET_LENGTH(s)` | `DATALENGTH(s)` | `LENGTH(s)` | `LENGTHB(s)` | `length(CAST(s AS BLOB))` |
| Substring | `SUBSTRING(s, start, n)`, `SUBSTRING(s FROM start FOR n)` | `SUBSTRING(s, start, n)` (n required) | `SUBSTRING(s, start, n)`, `SUBSTR` | `SUBSTR(s, start, n)` | `substr(s, start, n)` |
| Left / right n chars | `LEFT(s, n)`, `RIGHT(s, n)` | `LEFT`, `RIGHT` | `LEFT`, `RIGHT` | `SUBSTR(s, 1, n)`, `SUBSTR(s, -n)` | `substr(s, 1, n)`, `substr(s, -n)` |
| Trim both sides | `TRIM(s)` | `TRIM(s)` (2017+), else `LTRIM(RTRIM(s))` | `TRIM(s)` | `TRIM(s)` | `trim(s)` |
| Trim one side / chars | `LTRIM(s)`, `RTRIM(s)`, `TRIM(BOTH 'x' FROM s)` | `LTRIM`, `RTRIM`, `TRIM('x' FROM s)` (2017+) | `LTRIM`, `RTRIM`, `TRIM(BOTH 'x' FROM s)` | `LTRIM(s, 'x')`, `RTRIM(s, 'x')`, `TRIM(BOTH 'x' FROM s)` | `ltrim(s, 'x')`, `rtrim(s, 'x')` |
| Replace | `REPLACE(s, from, to)` | same | same | same | same |
| Upper / lower | `UPPER(s)`, `LOWER(s)` | same | same | same | same (ASCII only) |
| Capitalise words | `INITCAP(s)` | no | no | `INITCAP(s)` | no |
| Position of a substring (1-based, 0 = not found) | `POSITION(sub IN s)`, `STRPOS(s, sub)` | `CHARINDEX(sub, s)` | `LOCATE(sub, s)`, `INSTR(s, sub)` | `INSTR(s, sub)` | `instr(s, sub)` |
| Left pad | `LPAD(s, n, '0')` | `RIGHT(REPLICATE('0', n) + s, n)` or `FORMAT(x, '00000')` | `LPAD(s, n, '0')` | `LPAD(s, n, '0')` | `substr('00000' \|\| s, -5)` |
| Right pad | `RPAD(s, n, ' ')` | `s + REPLICATE(' ', n)` | `RPAD(s, n, ' ')` | `RPAD(s, n, ' ')` | no |
| Repeat | `REPEAT(s, n)` | `REPLICATE(s, n)` | `REPEAT(s, n)` | `RPAD(s, n * LENGTH(s), s)` | `replace(hex(zeroblob(n)), '00', s)` |
| Reverse | `REVERSE(s)` | `REVERSE(s)` | `REVERSE(s)` | `REVERSE(s)` (undocumented) | no |
| ASCII code / character | `ASCII(s)`, `CHR(n)` | `ASCII(s)`, `CHAR(n)` | `ASCII(s)`, `CHAR(n)` | `ASCII(s)`, `CHR(n)` | `unicode(s)`, `char(n)` |
| Nth piece of a delimited string | `SPLIT_PART(s, ',', n)` | `STRING_SPLIT(s, ',')` (2016+, returns rows, order not guaranteed) | `SUBSTRING_INDEX(SUBSTRING_INDEX(s, ',', n), ',', -1)` | `REGEXP_SUBSTR(s, '[^,]+', 1, n)` | recursive CTE |
| Translate characters | `TRANSLATE(s, from, to)` | `TRANSLATE` (2017+) | no (nested `REPLACE`) | `TRANSLATE(s, from, to)` | no |

- Positions start at 1 in all five engines. `SUBSTR(s, 0, n)` on Oracle behaves like start 1; negative start counts from the end on Oracle and SQLite.
- Argument order differs: `CHARINDEX(sub, s)`, `LOCATE(sub, s)` and `STRPOS(s, sub)`/`INSTR(s, sub)` are not the same order.
- `LIKE` wildcards: `%` any string, `_` one character. SQL Server also has `[a-c]`, `[^a-c]`.
- Strings in SQL use single quotes `'text'`. Double quotes are for names (except MySQL by default).

## 6. Regex and pattern matching

| Need | PostgreSQL | SQL Server | MySQL | Oracle | SQLite |
|---|---|---|---|---|---|
| Matches regex | `s ~ 'pat'` (`~*` ignores case) | no native regex before 2025; use `LIKE`, `PATINDEX` | `s REGEXP 'pat'`, `REGEXP_LIKE(s, 'pat')` | `REGEXP_LIKE(s, 'pat')` (`'i'` flag for case) | `s REGEXP 'pat'` only if the application defines it |
| Replace by regex | `REGEXP_REPLACE(s, 'pat', 'rep', 'g')` (`'g'` = all matches) | no | `REGEXP_REPLACE(s, 'pat', 'rep')` (8.0+) | `REGEXP_REPLACE(s, 'pat', 'rep')` (all matches by default) | no |
| Extract the match | `SUBSTRING(s FROM 'pat')`, `(REGEXP_MATCH(s, 'pat'))[1]` | no | `REGEXP_SUBSTR(s, 'pat')` (8.0+) | `REGEXP_SUBSTR(s, 'pat')` | no |
| Count matches | `REGEXP_COUNT(s, 'pat')` (15+) | no | no | `REGEXP_COUNT(s, 'pat')` | no |
| Case-insensitive LIKE | `s ILIKE 'a%'` | `LIKE` (default collation is case-insensitive) | `LIKE` (same) | `LOWER(s) LIKE 'a%'` | `LIKE` (ASCII case-insensitive by default) |
| Simple wildcard match, case-sensitive | `LIKE` | `LIKE ... COLLATE Latin1_General_CS_AS` | `BINARY s LIKE 'a%'` | `LIKE` | `GLOB 'a*'` |
| Escape a wildcard | `LIKE 'a\%' ` (backslash default) | `LIKE 'a!%' ESCAPE '!'` | `LIKE 'a\%'` | `LIKE 'a\%' ESCAPE '\'` | `LIKE 'a!%' ESCAPE '!'` |

- Regex flavours differ: PostgreSQL uses POSIX (ARE), MySQL 8 uses ICU, Oracle uses POSIX ERE with some Perl extras. Keep patterns simple when porting.
- SQL Server 2025 adds `REGEXP_LIKE` and related functions (mark: not verified against a running instance).

## 7. Dates

| Need | PostgreSQL | SQL Server | MySQL | Oracle | SQLite |
|---|---|---|---|---|---|
| Now (date + time) | `NOW()`, `CURRENT_TIMESTAMP` | `GETDATE()`, `SYSDATETIME()`, `CURRENT_TIMESTAMP` | `NOW()`, `CURRENT_TIMESTAMP` | `SYSDATE`, `SYSTIMESTAMP`, `CURRENT_TIMESTAMP` | `datetime('now')` (UTC) |
| Today (date only) | `CURRENT_DATE` | `CAST(GETDATE() AS date)` | `CURDATE()`, `CURRENT_DATE` | `TRUNC(SYSDATE)` | `date('now')`, `CURRENT_DATE` |
| Add a duration | `d + INTERVAL '1 day'`, `d + 1` (date) | `DATEADD(day, 1, d)` | `d + INTERVAL 1 DAY`, `DATE_ADD(d, INTERVAL 1 DAY)` | `d + 1`, `d + INTERVAL '1' DAY` | `date(d, '+1 day')` |
| Add months | `d + INTERVAL '1 month'` | `DATEADD(month, 1, d)` | `d + INTERVAL 1 MONTH` | `ADD_MONTHS(d, 1)` | `date(d, '+1 month')` |
| Difference in days | `d2 - d1` (dates give an integer) | `DATEDIFF(day, d1, d2)` | `DATEDIFF(d2, d1)` | `d2 - d1` (can have decimals) | `julianday(d2) - julianday(d1)` |
| Difference in other units | `EXTRACT(EPOCH FROM (t2 - t1))` seconds, `AGE(t2, t1)` | `DATEDIFF(unit, t1, t2)` | `TIMESTAMPDIFF(unit, t1, t2)` | `MONTHS_BETWEEN(d2, d1)`, `(t2 - t1) * 24 * 60` minutes | `(julianday(t2) - julianday(t1)) * 86400` seconds |
| Extract year / month / day | `EXTRACT(YEAR FROM d)`, `DATE_PART('year', d)` | `YEAR(d)`, `DATEPART(year, d)` | `YEAR(d)`, `EXTRACT(YEAR FROM d)` | `EXTRACT(YEAR FROM d)` | `strftime('%Y', d)` (text) |
| Day of week | `EXTRACT(DOW FROM d)` (0 = Sunday), `ISODOW` (1 = Monday) | `DATEPART(weekday, d)` (depends on `SET DATEFIRST`) | `WEEKDAY(d)` (0 = Monday), `DAYOFWEEK(d)` (1 = Sunday) | `TO_CHAR(d, 'D')` (depends on `NLS_TERRITORY`) | `strftime('%w', d)` (0 = Sunday) |
| First day of month | `DATE_TRUNC('month', d)::date` | `DATEFROMPARTS(YEAR(d), MONTH(d), 1)`, `DATETRUNC(month, d)` (2022+) | `DATE_FORMAT(d, '%Y-%m-01')` | `TRUNC(d, 'MM')` | `date(d, 'start of month')` |
| Last day of month | `(DATE_TRUNC('month', d) + INTERVAL '1 month - 1 day')::date` | `EOMONTH(d)` | `LAST_DAY(d)` | `LAST_DAY(d)` | `date(d, 'start of month', '+1 month', '-1 day')` |
| Cut the time off | `d::date`, `DATE_TRUNC('day', d)` | `CAST(d AS date)` | `DATE(d)` | `TRUNC(d)` | `date(d)` |
| Format as text | `TO_CHAR(d, 'YYYY-MM-DD')` | `FORMAT(d, 'yyyy-MM-dd')` (slow), `CONVERT(varchar(10), d, 23)` | `DATE_FORMAT(d, '%Y-%m-%d')` | `TO_CHAR(d, 'YYYY-MM-DD')` | `strftime('%Y-%m-%d', d)` |
| Parse text to date | `TO_DATE(s, 'YYYY-MM-DD')` | `CONVERT(date, s, 23)`, `TRY_CONVERT` | `STR_TO_DATE(s, '%Y-%m-%d')` | `TO_DATE(s, 'YYYY-MM-DD')` | dates are text `'YYYY-MM-DD'` |
| Build a date | `MAKE_DATE(y, m, d)` | `DATEFROMPARTS(y, m, d)` | `MAKEDATE`, `STR_TO_DATE` | `DATE '2026-12-01'` | `date('2026-12-01')` |
| Date literal | `DATE '2026-12-01'` | `'2026-12-01'` (ISO `'20261201'` is safest) | `'2026-12-01'` | `DATE '2026-12-01'` | `'2026-12-01'` |

- `CURRENT_TIMESTAMP` is the standard way to get the current time and works on all five.
- `DATEDIFF` does not mean the same thing on every engine, and two engines do not have it at all. See "DATEDIFF across engines" below.
- Oracle `DATE` also stores the time. `SYSDATE` is the server's time, `CURRENT_DATE` is the session time zone.
- Format codes differ: `YYYY-MM-DD HH24:MI:SS` (PostgreSQL, Oracle), `yyyy-MM-dd HH:mm:ss` (SQL Server `FORMAT`), `%Y-%m-%d %H:%i:%s` (MySQL), `%Y-%m-%d %H:%M:%S` (SQLite). Same letter, different meaning: MySQL `%i` is minutes, `%m` is month.
- SQLite has no date type: dates are text, numbers or Julian days, and the `date()`, `datetime()`, `strftime()` functions work on ISO text.

### DATEDIFF across engines

| Engine | What exists | Arguments | What it counts |
|---|---|---|---|
| PostgreSQL | no `DATEDIFF` (tested: function does not exist) | `d2 - d1` | `date - date` is an integer number of days. `timestamp - timestamp` is an `interval`. |
| MySQL | `DATEDIFF(end, start)` and `TIMESTAMPDIFF(unit, start, end)` | `DATEDIFF` takes exactly 2 arguments (tested: `DATEDIFF(day, a, b)` is error 1582) | `DATEDIFF`: whole calendar days, the time part is ignored. `TIMESTAMPDIFF`: complete units, truncated. |
| SQL Server | `DATEDIFF(unit, start, end)`, `DATEDIFF_BIG` | 3 arguments, start first | Number of unit boundaries crossed, not complete units. Returns `int`. |
| Oracle | no `DATEDIFF` | `d2 - d1` | `DATE - DATE` is a number of days with a fraction (a `DATE` has a time). `TIMESTAMP - TIMESTAMP` is an `INTERVAL DAY TO SECOND`. |
| SQLite | no `DATEDIFF` (tested: no such function) | `julianday(d2) - julianday(d1)` | Fractional days. |

Same pair, different answers. Start `'2026-12-02 23:59:59'`, end `'2026-12-03 00:00:01'` (2 seconds apart, one midnight crossed):

| Expression | Result | Tested |
|---|---|---|
| MySQL `DATEDIFF(end, start)` | 1 | yes |
| MySQL `TIMESTAMPDIFF(DAY, start, end)` | 0 | yes |
| SQL Server `DATEDIFF(day, start, end)` | 1 (one midnight boundary) | no, from docs |
| PostgreSQL `EXTRACT(DAY FROM end - start)` | 0 | yes |
| PostgreSQL `end::date - start::date` | 1 | yes (same cast rule as MySQL `DATEDIFF`) |
| SQLite `julianday(end) - julianday(start)` | 0.0000231 | yes |
| Oracle `end - start` | 0.0000231 | no, from docs |

More behaviours that differ:

- Argument order: MySQL `DATEDIFF(end, start)`, SQL Server `DATEDIFF(unit, start, end)`. Swapping them flips the sign. MySQL: `DATEDIFF('2026-12-31', '2027-01-01')` is -1 (tested).
- Boundaries versus full units. SQL Server `DATEDIFF(year, '2026-12-31', '2027-01-01')` is 1 (a year boundary is crossed). MySQL `TIMESTAMPDIFF(YEAR, '2026-12-31', '2027-01-01')` is 0, and `TIMESTAMPDIFF(MONTH, '2026-01-31', '2026-02-28')` is 0 (both tested).
- Time of day: MySQL `DATEDIFF('2026-12-02 23:59:59', '2026-12-02 00:00:00')` is 0 (tested). SQL Server `DATEDIFF(day, ...)` also only counts midnights crossed, and `DATEDIFF(week, ...)` counts Sundays crossed whatever `SET DATEFIRST` says (docs).
- Invalid input: MySQL returns NULL for `DATEDIFF('2026-13-45', '2026-12-01')` (tested, with a warning). PostgreSQL and SQL Server raise an error.
- Result type and range: SQL Server returns `int` and raises an overflow error for large minute, second or finer differences; use `DATEDIFF_BIG` (docs).
- PostgreSQL `AGE(d2, d1)` returns years, months and days, not a count: `AGE(DATE '2027-03-15', DATE '2026-01-31')` is `1 year 1 mon 15 days` (tested).
- Portable whole-day difference: cast both sides to `date`, then use the engine's own form (`d2::date - d1::date`, `DATEDIFF(d2, d1)`, `DATEDIFF(day, d1, d2)`, `TRUNC(d2) - TRUNC(d1)`, `CAST(julianday(date(d2)) - julianday(date(d1)) AS INTEGER)`).

## 8. Casting

| Need | PostgreSQL | SQL Server | MySQL | Oracle | SQLite |
|---|---|---|---|---|---|
| Standard cast | `CAST(x AS INTEGER)` | same | same (types: `SIGNED`, `UNSIGNED`, `CHAR`, `DECIMAL(p,s)`, `DATE`, ...) | same | same (affinity: `INTEGER`, `REAL`, `TEXT`) |
| Short form | `x::integer` | `CONVERT(INT, x)` | `CONVERT(x, SIGNED)` | `TO_NUMBER(s)`, `TO_CHAR(x)`, `TO_DATE(s, fmt)` | none |
| Cast that returns NULL on failure | none before 16 (`pg_input_is_valid` is 16+) | `TRY_CAST(x AS INT)`, `TRY_CONVERT` (2012+) | `CAST` gives NULL or a warning depending on `sql_mode` | `CAST(s AS NUMBER DEFAULT NULL ON CONVERSION ERROR)` (12.2+) | `CAST` never fails, `'abc'` becomes 0 |
| Number to text with format | `TO_CHAR(x, 'FM999,999.00')` | `FORMAT(x, 'N2')`, `CONVERT(varchar, x)` | `FORMAT(x, 2)` | `TO_CHAR(x, 'FM999,999.00')` | `printf('%.2f', x)` |
| Text to boolean | `'t'::boolean`, `'true'::boolean` | no boolean (`BIT`) | `TRUE` is 1 | no boolean column before 23ai | 0 and 1 |

- Implicit conversions differ: SQL Server, MySQL, Oracle and SQLite quietly turn text into numbers in arithmetic (`'1' + 1` is 2), PostgreSQL does it for a bare literal but raises an error for a text column. Cast explicitly.
- MySQL `CAST(x AS INT)` is not accepted on older versions; use `SIGNED` (`INTEGER` is accepted from 8.0.17).

## 9. Window functions

| Need | PostgreSQL | SQL Server | MySQL | Oracle | SQLite |
|---|---|---|---|---|---|
| Available since | 8.4 | 2005 (frames 2012) | 8.0 | 8i | 3.25 |
| Row number | `ROW_NUMBER() OVER (PARTITION BY g ORDER BY x)` | same | same | same | same |
| Rank with / without gaps | `RANK()`, `DENSE_RANK()` | same | same | same | same |
| Previous / next row | `LAG(x, 1, 0) OVER (...)`, `LEAD` | same | same | same | same |
| Buckets | `NTILE(4) OVER (...)` | same | same | same | same |
| First / last in group | `FIRST_VALUE(x) OVER (...)` | same (2012+) | same | same | same |
| Running total | `SUM(x) OVER (ORDER BY d ROWS UNBOUNDED PRECEDING)` | same | same | same | same |
| Conditional aggregate | `COUNT(*) FILTER (WHERE c)` | `SUM(CASE WHEN c THEN 1 ELSE 0 END)` | same as SQL Server | same as SQL Server | `COUNT(*) FILTER (WHERE c)` (3.30+) |
| Named window | `WINDOW w AS (...)` | `WINDOW` (2022+) | `WINDOW` | no | `WINDOW` |
| Median | `PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY x)` | `PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY x) OVER ()` | no (use `ROW_NUMBER`) | `MEDIAN(x)` | no |

- With `ORDER BY` and no frame, the default frame is `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`: ties get the same running total. Write `ROWS` to get row by row.
- You cannot use a window function in `WHERE`. Wrap it in a subquery or CTE and filter outside (`QUALIFY` exists on Snowflake, BigQuery and others, not on these five).
- MySQL 5.7 and older have no window functions and no CTE.

## 10. CTE and recursive CTE

| Need | PostgreSQL | SQL Server | MySQL | Oracle | SQLite |
|---|---|---|---|---|---|
| Simple CTE | `WITH c AS (...) SELECT ...` | same | same (8.0+) | same | same (3.8.3+) |
| Recursive keyword | `WITH RECURSIVE` | `WITH` (no `RECURSIVE`) | `WITH RECURSIVE` | `WITH` (no `RECURSIVE`, 11gR2+) | `WITH RECURSIVE` |
| Depth limit | none (watch infinite loops) | 100 by default, `OPTION (MAXRECURSION n)` | `cte_max_recursion_depth` = 1000 | none | none |
| Numbers 1 to n | `generate_series(1, n)` | recursive CTE | recursive CTE | `SELECT LEVEL FROM dual CONNECT BY LEVEL <= n` | recursive CTE, `generate_series` extension |
| Hierarchy | recursive CTE | recursive CTE | recursive CTE | recursive CTE or `CONNECT BY PRIOR` | recursive CTE |

```sql
-- Numbers 1 to 5 (PostgreSQL, MySQL, SQLite)
WITH RECURSIVE n(i) AS (
  SELECT 1
  UNION ALL
  SELECT i + 1 FROM n WHERE i < 5
)
SELECT i FROM n;

-- SQL Server and Oracle: same query without the word RECURSIVE
-- (Oracle: SELECT 1 FROM dual)
WITH n(i) AS (
  SELECT 1
  UNION ALL
  SELECT i + 1 FROM n WHERE i < 5
)
SELECT i FROM n;
```

- Oracle needs the column list after the CTE name (`n(i)`) for a recursive CTE. SQL Server too, unless the anchor query aliases its columns.
- On SQL Server, a CTE cannot be preceded by a statement without `;`: write `;WITH` or end the previous statement with a semicolon.
- Oracle derived tables do not accept `AS` for the table alias (`FROM (...) t`, not `FROM (...) AS t`). Column aliases accept `AS`.

## 11. Upsert, update with join, RETURNING

| Topic | PostgreSQL | SQL Server | MySQL | Oracle | SQLite |
|---|---|---|---|---|---|
| Upsert | `INSERT ... ON CONFLICT (id) DO UPDATE SET v = EXCLUDED.v`, `MERGE` (15+) | `MERGE` | `INSERT ... ON DUPLICATE KEY UPDATE v = VALUES(v)` (`VALUES()` deprecated since 8.0.20, use `... AS new ... v = new.v`) | `MERGE INTO t USING ... ON (...)` | `INSERT ... ON CONFLICT (id) DO UPDATE SET v = excluded.v` (3.24+) |
| Insert if not exists | `ON CONFLICT DO NOTHING` | `IF NOT EXISTS (...) INSERT ...` | `INSERT IGNORE` | `MERGE` with only `WHEN NOT MATCHED` | `INSERT OR IGNORE`, `ON CONFLICT DO NOTHING` |
| Update with join | `UPDATE t SET v = u.v FROM u WHERE t.id = u.id` | `UPDATE t SET v = u.v FROM t JOIN u ON t.id = u.id` | `UPDATE t JOIN u ON t.id = u.id SET t.v = u.v` | `MERGE` or `UPDATE t SET v = (SELECT u.v FROM u WHERE u.id = t.id)` | `UPDATE t SET v = u.v FROM u WHERE t.id = u.id` (3.33+) |
| Delete with join | `DELETE FROM t USING u WHERE t.id = u.id` | `DELETE t FROM t JOIN u ON t.id = u.id` | `DELETE t FROM t JOIN u ON t.id = u.id` | `DELETE FROM t WHERE id IN (SELECT id FROM u)` | `DELETE FROM t WHERE id IN (SELECT id FROM u)` |
| Return the changed rows | `INSERT ... RETURNING *` | `OUTPUT inserted.*` | not available (use `LAST_INSERT_ID()`) | `RETURNING col INTO :var` (PL/SQL) | `RETURNING *` (3.35+) |
| Insert several rows | `VALUES (...), (...)` | same (up to 1000) | same | `INSERT ALL INTO ... SELECT 1 FROM dual` (23ai accepts `VALUES (...), (...)`) | same |

```sql
-- PostgreSQL / SQLite upsert
INSERT INTO counters (name, n) VALUES ('visits', 1)
ON CONFLICT (name) DO UPDATE SET n = counters.n + 1;
```

- `ON CONFLICT` needs a unique index or primary key on the conflict columns.
- SQL Server `MERGE` has known concurrency and bug history; many teams use `UPDATE` then `INSERT` inside a transaction, or `MERGE ... WITH (HOLDLOCK)`.

## 12. Top-N per group

Portable version (works on all five, windows needed so MySQL 8.0+, SQLite 3.25+):

```sql
SELECT *
FROM (
  SELECT e.*,
         ROW_NUMBER() OVER (PARTITION BY dept ORDER BY salary DESC) AS rn
  FROM employees e
) ranked
WHERE rn <= 3;
```

- `ROW_NUMBER` gives exactly n rows per group. `RANK` / `DENSE_RANK` keep ties: use `DENSE_RANK() ... <= 3` for "top 3 salaries".
- Engine alternatives: PostgreSQL `SELECT DISTINCT ON (dept) ... ORDER BY dept, salary DESC` (top 1) and `CROSS JOIN LATERAL (... LIMIT n)`; SQL Server `CROSS APPLY (SELECT TOP 3 ... WHERE ...)`; MySQL 8.0.14+ `JOIN LATERAL`; Oracle 12c+ `CROSS APPLY` / `LATERAL` with `FETCH FIRST`.
- Overall top-N with ties: SQL Server `TOP n WITH TIES`, Oracle `FETCH FIRST n ROWS WITH TIES` (12c+), PostgreSQL `FETCH FIRST n ROWS WITH TIES` (13+).
- Nth highest value: `SELECT DISTINCT salary FROM (SELECT salary, DENSE_RANK() OVER (ORDER BY salary DESC) r FROM t) x WHERE r = n` (no `AS` before `x` on Oracle).

## 13. Case-insensitive comparison

| Engine | Default | Force case-insensitive | Force case-sensitive |
|---|---|---|---|
| PostgreSQL | case-sensitive | `ILIKE`, `LOWER(a) = LOWER(b)`, `citext` extension | default |
| SQL Server | insensitive (default collation `_CI_`) | default | `a = b COLLATE Latin1_General_CS_AS` |
| MySQL | insensitive (`_ci` collations) | default | `BINARY a = b`, `a COLLATE utf8mb4_bin = b` |
| Oracle | case-sensitive | `UPPER(a) = UPPER(b)`, or `NLS_COMP=LINGUISTIC` + `NLS_SORT=BINARY_CI` | default |
| SQLite | case-sensitive for `=`, but `LIKE` ignores case for ASCII | `a = b COLLATE NOCASE` (ASCII only) | default (`COLLATE BINARY`) |

A function on the column (`LOWER(col)`) prevents index use unless there is a matching functional index.

## 14. Pivot and unpivot

| Engine | Pivot (rows to columns) | Unpivot |
|---|---|---|
| All five (portable) | `SUM(CASE WHEN k = 'a' THEN v END) AS a, ... GROUP BY id` | `SELECT id, 'a' AS k, a AS v FROM t UNION ALL SELECT id, 'b', b FROM t` |
| SQL Server | `SELECT * FROM t PIVOT (SUM(v) FOR k IN ([a], [b])) p` | `UNPIVOT (v FOR k IN (a, b))` |
| Oracle | `PIVOT (SUM(v) FOR k IN ('a' AS a, 'b' AS b))` (11g+) | `UNPIVOT (v FOR k IN (a, b))` |
| PostgreSQL | `crosstab()` from the `tablefunc` extension, or `FILTER`: `SUM(v) FILTER (WHERE k = 'a')` | `CROSS JOIN LATERAL (VALUES ('a', a), ('b', b)) x(k, v)` |
| MySQL, SQLite | no `PIVOT`: use `CASE` | `UNION ALL` |

The column list of a native `PIVOT` is fixed in the query. A dynamic pivot needs dynamic SQL.

## 15. JSON basics

| Need | PostgreSQL | SQL Server | MySQL | Oracle | SQLite |
|---|---|---|---|---|---|
| Type | `JSON`, `JSONB` | text (`NVARCHAR`), native `json` in recent versions | `JSON` | `JSON` (21c+), else `VARCHAR2`/`CLOB` with `IS JSON` | text |
| Read a text value | `col ->> 'k'` | `JSON_VALUE(col, '$.k')` | `col ->> '$.k'` | `JSON_VALUE(col, '$.k')` | `col ->> '$.k'` (3.38+), `json_extract(col, '$.k')` |
| Read an object / array (as JSON) | `col -> 'k'` | `JSON_QUERY(col, '$.k')` | `col -> '$.k'`, `JSON_EXTRACT(col, '$.k')` | `JSON_QUERY(col, '$.k')` | `col -> '$.k'` |
| Nested path | `col #>> '{a,b}'` | `'$.a.b'` | `'$.a.b'` | `'$.a.b'` | `'$.a.b'` |
| Array to rows | `jsonb_array_elements(col)` | `OPENJSON(col)` | `JSON_TABLE(col, '$[*]' COLUMNS (...))` | `JSON_TABLE(col, '$[*]' COLUMNS (...))` | `json_each(col)` |
| Build an object | `jsonb_build_object('k', v)` | `SELECT ... FOR JSON PATH` | `JSON_OBJECT('k', v)` | `JSON_OBJECT('k' VALUE v)` (12.2+) | `json_object('k', v)` |
| Aggregate rows to array | `jsonb_agg(x)` | `FOR JSON PATH` | `JSON_ARRAYAGG(x)` | `JSON_ARRAYAGG(x)` | `json_group_array(x)` |
| Validate | `col IS JSON` (16+) | `ISJSON(col)` | `JSON_VALID(col)` | `col IS JSON` | `json_valid(col)` |
| Contains | `jsonb_col @> '{"k": 1}'` | no | `JSON_CONTAINS(col, '1', '$.k')` | `JSON_EXISTS(col, '$.k')` | no |

- Operators `->` and `->>` exist on PostgreSQL, MySQL and SQLite but mean slightly different things: path as a key (PostgreSQL) vs a JSON path (MySQL, SQLite).
- `JSON_VALUE` returns a scalar only; use `JSON_QUERY` for an object or array on SQL Server and Oracle.

## 16. Set operations and NULL-safe equality

| Need | PostgreSQL | SQL Server | MySQL | Oracle | SQLite |
|---|---|---|---|---|---|
| Union with / without duplicates | `UNION ALL`, `UNION` | same | same | same | same |
| Intersection | `INTERSECT` | `INTERSECT` | `INTERSECT` (8.0.31+) | `INTERSECT` | `INTERSECT` |
| Difference | `EXCEPT` | `EXCEPT` | `EXCEPT` (8.0.31+) | `MINUS` (`EXCEPT` from 21c) | `EXCEPT` |
| Equal, NULLs count as equal | `a IS NOT DISTINCT FROM b` | `a IS NOT DISTINCT FROM b` (2022+) | `a <=> b` | `DECODE(a, b, 1, 0) = 1` | `a IS b` |

## 17. Data types, names and case, server-side programming

### Data types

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

SQLite has dynamic typing: a column type is only an affinity (`INTEGER`, `REAL`, `TEXT`, `BLOB`, `NUMERIC`), `INTEGER PRIMARY KEY` auto-increments, and there is no boolean, date or JSON type.

### Names and case

- PostgreSQL folds unquoted names to lowercase, Oracle to uppercase.
- Quoting a name: `"name"` (standard, PostgreSQL, Oracle, SQLite; SQL Server accepts it too), `[name]` (SQL Server), `` `name` `` (MySQL).
- Text comparison: see section 13.

### Server-side programming

| Topic | PostgreSQL | SQL Server | MySQL | Oracle |
|---|---|---|---|---|
| Procedural language | PL/pgSQL | T-SQL | stored procedures (more limited) | PL/SQL |
| Variable | `DECLARE v int;` in a block | `DECLARE @v int;` | `DECLARE v INT;` / `SET @v = 1;` | `v NUMBER;` in `DECLARE` |

## 18. Comments

| Engine | Line comment | Block comment | Nested block comments | Also |
|---|---|---|---|---|
| PostgreSQL | `-- text` (no space needed after `--`) | `/* ... */` | yes: `/* a /* b */ c */` is one comment | `#` is not a comment (syntax error) |
| MySQL | `-- text` (a space, tab or control character is required after `--`), `# text` | `/* ... */` | no: the comment ends at the first `*/` | `/*! ... */` is executed by MySQL and ignored elsewhere; `/*!80000 ... */` runs only on 8.0.0+; `/*+ ... */` optimizer hints |
| SQL Server | `-- text` | `/* ... */` | yes | `#` starts a temporary table name, not a comment |
| Oracle | `-- text` | `/* ... */` | no (docs list none) | `/*+ ... */` and `--+ ...` are optimizer hints, not plain comments |
| SQLite | `-- text` | `/* ... */` | no: the comment ends at the first `*/` | `#` is a syntax error; `/*! ... */` is a plain comment |

Tested on PostgreSQL 16.2, MySQL 8.0.36 and SQLite 3.37.2. SQL Server and Oracle come from the vendor docs and were not run.

- `--` without a space is the main trap. `SELECT 1--1` returns 1 on PostgreSQL and SQLite (comment), and 2 on MySQL (`1 - (-1)`).
- `#` works only on MySQL. It is a syntax error on SQLite and PostgreSQL.
- Nested comments: `/* a /* b */ c */` is fine on PostgreSQL and SQL Server. On MySQL and SQLite the comment stops at the first `*/`, so ` c */` is read as SQL and fails. On PostgreSQL, the same text with a missing closing `*/` fails with "unterminated /* comment".
- MySQL `/*! ... */` is code, not a comment: `SELECT /*! 5 + */ 1` returns 6 on MySQL, and 1 where it is a plain comment. `/*!99999 ... */` is skipped on a server older than version 99999.
- Portable choice: `-- ` with a space after the dashes for a line comment, and a non-nested `/* ... */` for a block. Both work on all five engines.
- Comments that change behaviour: hints (`/*+ ... */` on Oracle and MySQL) and the MySQL `/*! ... */` form. Do not strip them blindly.

## 19. Sources and caveats

- https://sqlly.app/fr/sql-functions
- https://sqlly.app/fr/sql-dialects
- https://www.sql-workbench.eu/dbms_comparison.html
- https://en.wikipedia.org/wiki/Comparison_of_SQL_database_management_systems
- https://learn.microsoft.com/en-us/sql/t-sql/functions/string-agg-transact-sql
- https://www.postgresql.org/docs/current/functions.html
- https://dev.mysql.com/doc/refman/8.0/en/functions.html
- https://learn.microsoft.com/en-us/sql/t-sql/functions/functions
- https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/Functions.html
- https://learn.microsoft.com/en-us/sql/t-sql/functions/datediff-transact-sql
- https://learn.microsoft.com/en-us/sql/t-sql/language-elements/slash-star-comment-transact-sql
- https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/Comments.html
- https://www.sqlite.org/lang_corefunc.html, https://www.sqlite.org/lang_datefunc.html, https://www.sqlite.org/lang_upsert.html

How this file was checked: the comment syntax and `DATEDIFF` sections were run on PostgreSQL 16.2, MySQL 8.0.36 and SQLite 3.37.2 (items marked "tested"); the SQL Server and Oracle parts of those two sections are from vendor docs and were not run. The other PostgreSQL 16.2 and SQLite 3.37.2 snippets (modulo, integer division, `iif`, `GREATEST`, string functions, dates, casts, recursive CTE, upsert, `RETURNING`, update with join, top-N, `FILTER`, windows, JSON, set operations) were executed. SQLite 3.37 has no `->>` and no `concat_ws`, which matches the version numbers given (3.38 and 3.44). SQL Server, MySQL and Oracle entries were checked against vendor documentation or the reference sites above but not run. Points to double check on your version: SQL Server 2025 regex functions, Oracle `EXCEPT` (21c), `REVERSE` on Oracle (undocumented), `CONCAT` NULL behaviour, MySQL `CAST(x AS INT)` wording, the SQLite math functions build option, and the PostgreSQL `IS JSON` (16+) and `REGEXP_COUNT` (15+) version numbers.

