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

#### Ex.
```sql
SHOW TABLES;
```
##### Returns
```lua
{ "users" }
```

### `SHOW SCHEMA`
```sql
SHOW SCHEMA <table>
```
Returns the [schema](#Schema) table for selected table

#### Ex.
Get the schema for `users`
```sql
SHOW SCHEMA users
```
##### Returns
```lua
{
    password = { type = "string", unique = false },
    access = { type = "string", unique = false },
    origin = { type = "string", unique = false },
    perms = { type = "string", unique = false },
    name = { type = "string", unique = false }
}
```

## `INSERT`
```sql
INSERT INTO <table> {<column>} VALUES {<value>}
```
Insert a new row into table with specified values. Column and value order must match

#### Ex.
Add a new row to `users`, setting `name` to `user1`, and `password` to `password1`
```sql
INSERT INTO users name, password VALUES "user1", "password1";
```
##### Returns
```lua
"Row inserted"
```

## `SELECT`
```sql
SELECT <cols> FROM <table> [WHERE <condition>]
```
Return selected columns from table. `<cols>` may be `*` to get all columns.

#### Ex.
Get the value of `password` from `users` where `name` is `user1`
```sql
SELECT password FROM users WHERE name="user1";
```
##### Returns
```lua
{
    { password = 'password1' }
}
```

## `UPDATE`
```sql
UPDATE <table> SET {<column>=<value>} [WHERE <condition>]
```
Update row in table

#### Ex.
Set the value `password` for `user1` in `users` to `password2`
```sql
UPDATE users SET password="password2" WHERE name="user1";
```
##### Returns
```lua
"1 row updated"
```

## `CREATE`
```sql
CREATE TABLE <table> ( {<col> <type> [UNIQUE] [NOT_NIL] [PRIMARY_KEY] [def=<default>]} )
```
Create a new table, setting [schema](#Schema).

#### Ex.
Create a new table called `table1` with 2 columns: `id` witch holds a `number` and is the primary key, and `value` witch holds a `number`, can not be empty, and has a default of `0`
```sql
CREATE TABLE table1 ( id number PRIMARY_KEY, value number NOT_NIL def=0 );
```
##### Returns
```lua
"Table `table1` created"
```

## `ALTER`
### `ADD`
```sql
ALTER TABLE <table> ADD <column> <type> [UNIQUE] [NOT_NIL] [PRIMARY_KEY] [def=<default>]
```
Alters the [schema](#Schema) for a column of a table.

#### Ex.
Add a new `string` column called `comment` to `table1`
```sql
ALTER TABLE table1 ADD comment string;
```
##### Returns
```lua
"Column added"
```

### `DROP`
```sql
ALTER TABLE <table> DROP <column>
```
Removes a column from table

#### Ex.
Remove the `score` column from `table`
```sql
ALTER TABLE table1 DROP score;
```
##### Returns
```lua
"Column dropped"
```

### `MODIFY`
```sql
ALTER TABLE <table> MODIFY <column> <type> [UNIQUE] [NOT_NIL] [PRIMARY_KEY] [def=<default>]
```
Modifies the [schema](#Schema) of a column without modifying any rows

#### Ex.
Change the default of the `value` column in `table1` to `100`
```sql
ALTER TABLE table1 MODIFY value number NOT_NIL def=100;
```
##### Returns
```lua
"Column altered"
```

## `GET TABLES`
```sql
GET TABLES
```
Get the tables in this database

#### Ex.
```sql
GET TABLES;
```
##### Returns
```lua
{ "users" }
```

## `GET SCHEMA`
```sql
GET SCHEMA <table>
```
Returns the [schema](#Schema) table for selected table

#### Ex.
Get the schema for `users`
```sql
GET SCHEMA users
```
Returns
```lua
{
    password = { type = "string", unique = false },
    access = { type = "string", unique = false },
    origin = { type = "string", unique = false },
    perms = { type = "string", unique = false },
    name = { type = "string", unique = false }
}
```

## `DELETE`
```sql
DELETE FROM <table> WHERE <condition>
```
Delete a row from table

#### Ex.
Delete all rows from `users` where `name` is `user1` and `password` is `password2`
```sql
DELETE FROM users WHERE name="user1", password="password2"
```
##### Returns
```lua
"1 row deleted"
```

# `WHERE` clause
```sql
WHERE {<column>=<value>}
```
Row selector for various commands. All column/value pairs must match

#### Ex.
Select all columns from `users` where `origin` is `*` and `access` is `*`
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
| `BETWEEN` | `<column> BETWEEN <minimum>, <maximum>` | Column is between minimum and maximum, inclusively |
| `IN` | `<column> IN {<value>}` | Column is is in value set |
| `NOT` | `NOT <condition>` | Condition is false |
| `AND` | `<condition1> AND <condition2>` | Condition 1 and Condition 2 are true |
| `OR` | `<condition1> OR <condition2>` | Condition 1 or Condition 2 are true |

Conditions are evaluated left to right. This means that the condition 1 for `AND` and `OR` is the result of all conditions to the left.

#### Ex.

Select all columns from `users` where `origin` is `*` and `access` is either `*` or `netdb`
```sql
SELECT * FROM users WHERE origin = "*" AND access IN "*", "netdb";
```
Select all columns from `table` where `value` is less than `0` and greater than `3`
```sql
SELECT * FROM table1 WHERE NOT value BETWEEN 0, 3;
```

# Schema

Columns type may be `string`, `number`, or `boolean`.

Columns marked as `UNIQUE` may not have the same value in multiple rows.

Columns marked as `NOT_NIL` may not have `nil` set to their value.

Columns marked as `PRIMARY_KEY` are automatically marked `UNIQUE` and `NOT_NIL`.

Columns with a default value will have that value set on row insert if not provided.