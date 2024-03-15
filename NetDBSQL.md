NetDB uses an SQL type syntax for commands. It is based on MySQL, but with a few important differences

# Syntax

Text enclosed in `<>` is replaced with user values.

Components enclosed are `[]` is optional.

Components separated by `|` are a list of options.

Components inside `{}` can be repeated with `', '` separating elements (a comma followed by a space).

String literal values should be enclosed in `""`.

Optional sections that end with `...` may be repeated without comma

Commands can be separated by a `;`.

# Commands

## `SHOW`
```sql
SHOW DATABASE|TABLES
```
Returns a list of databases or tables
### `SHOW SCHEMA`
```sql
SHOW SCHEMA <table>
```
Returns the [schema](#Schema) table for selected table

## `INSERT`
```sql
INSERT INTO <table> {<column>} VALUES {<value>}
```
Insert a new row into table with specified values. Column and value order must match

ex.
```sql
INSERT INTO users name, password VALUES "user1", "password1";
```

## `SELECT`
```sql
SELECT <cols> FROM <table> [WHERE <condition>]
```
Return selected columns from table. `<cols>` may be `*` to get all columns.

ex.
```sql
SELECT password FROM users WHERE name="user1";
```

## `UPDATE`
```sql
UPDATE <table> SET {<column>=<value>} [WHERE <condition>]
```
Update row in table

ex.
```sql
UPDATE users SET password="password2" WHERE name="user1";
```

## `CREATE`
```sql
CREATE TABLE <table> ( {<col> <type> [UNIQUE] [NOT_NIL] [PRIMARY_KEY] [def=<default>]} )
```
Create a new table, setting [schema](#Schema).

ex.
```sql
CREATE TABLE table1 ( id number PRIMARY_KEY, value number NOT_NIL def=0 );
```

## `ALTER`
### `ADD`
```sql
ALTER TABLE <table> ADD <column> <type> [UNIQUE] [NOT_NIL] [PRIMARY_KEY] [def=<default>]
```
Alters the [schema](#Schema) for a column of a table.

ex.
```sql
ALTER TABLE table1 ADD comment string;
```
### `DROP`
```sql
ALTER TABLE <table> DROP <column>
```
Removes a column from table

ex.
```sql
ALTER TABLE table1 DROP score;
```
### `MODIFY`
```sql
ALTER TABLE <table> MODIFY <column> <type> [UNIQUE] [NOT_NIL] [PRIMARY_KEY] [def=<default>]
```
Modifies the [schema](#Schema) of a column without modifying any rows

ex.
```sql
ALTER TABLE table1 MODIFY value number NOT_NIL def=100;
```

## `GET TABLES`
```sql
GET TABLES
```
Get the tables in this database

## `GET SCHEMA`
```sql
GET SCHEMA <table>
```
Returns the [schema](#Schema) table for selected table

## `DELETE`
```sql
DELETE FROM <table> WHERE <condition>
```
Delete a row from table

ex.
```sql
DELETE FROM users WHERE name="user1", password="password2"
```

# `WHERE` clause
```sql
WHERE {<column>=<value>}
```
Row selector for various commands. All column/value pairs must match

ex.
```sql
SELECT * FROM users WHERE origin="*", access="*";
```

## Advanced Syntax (version >= 0.8)
```sql
WHERE [NOT] <column> =|>|<|>=|<=|!=|BETWEEN|IN <value> [AND|OR <column> =|>|<|>=|<=|!=|BETWEEN|IN <value> ...]
```
| Operator | Syntax | Description |
|----------|--------|-------------|
| `=` | `<column> = <value>` | Column is equal to value |
| `<` | `<column> < <value>` | Column is less than value |
| `>` | `<column> > <value>` | Column is greater than value |
| `<=` | `<column> <= <value>` | Column is less than or equal to value |
| `>=` | `<column> >= <value>` | Column is greater than or equal to value |
| `!=` | `<column> != <value>` | Column is NOT equal to value |
| `BETWEEN` | `<column> BETWEEN <minimum>, <maximum>` | Column is between minimum and maximum |
| `IN` | `<column> IN {<value>}` | Column is is in value set |
| `NOT` | `NOT <condition>` | Condition is false |
| `AND` | `<condition1> AND <condition2>` | Condition 1 and Condition 2 are true |
| `OR` | `<condition1> OR <condition2>` | Condition 1 or Condition 2 are true |

ex.
```sql
SELECT * FROM users WHERE origin = "*" AND access IN "*", "netdb";
```
```sql
SELECT * FROM table1 WHERE NOT value BETWEEN 0, 3;
```

# Schema

Columns type may be `string`, `number`, or `boolean`.

Columns marked as `UNIQUE` may not have the same value in multiple rows.

Columns marked as `NOT_NIL` may not have `nil` set to their value.

Columns marked as `PRIMARY_KEY` are automatically marked `UNIQUE` and `NOT_NIL`.

Columns with a default value will have that value set on row insert if not provided.