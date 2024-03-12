# Class: `DBConnector`

NetDB remote connection handler

## Constructor: `_G.netdb.createConnector(server: string|NetAddress, db: string, port: number, log: Logger)`
Create a new DBConnector

## Fields
| Variable | Description |
|----------|-------------|
| `server: string\|NetAddress` | Database server address |
| `db: string` | Database name |
| `port: number` | Database server port |
| `_user: DBUserCredentials?` | User credentials for remote |
| `__log: Logger` | Logger for connection |

## Instance Functions
| Signature | Return | Description |
|-----------|--------|-------------|
| [`ping()`](#ping) | `boolean` | Ping remote database |
| [`setCredentials(name: string, password: string)`](#setCredentials) | `nil` | Set user credentials |
| [`get(table: string, sCols: string[], sVals: any[], cols: string[])`](#get) | `boolean, string\|table` | Get data from database |
| [`put(table: string, sCols: string[], sVals: any[], dCols: string[], dVals: any[])`](#put) | `boolean, boolean\|string` | Put data into the database |
| [`insert(table: string, cols: string[], vals: any[])`](#insert) | `boolean, boolean\|string` | Insert a new row |
| [`exists(table: string, cols: string[], vals: any[])`](#exists) | `boolean, boolean\|string` | Check if a row exits with selector |
| [`run(command: string)`](#run) | `boolean, string\|table` | Run an SQL style command |

## Classes

[`DBUserCredentials`](#DBUserCredentials)

# Detail

## Instance Functions

### `ping`
```lua
DBConnector:ping(): boolean
```
Ping remote database to check connectionIds
#### Returns
- `successful: boolean`

---

### `setCredentials`
```lua
DBConnector:setCredentials(name: string, password: string)`](#setCredentials): nil
```
Set user credentials
#### Parameters
- `name: string` - username
- `password: string` - password

---

### `get`
```lua
DBConnector:get(table: string, sCols: string[], sVals: any[], cols: string[]): boolean, string|table
```
Get data from database
#### Parameters
- `table: string` - table name
- `sCols: string[]` - list of columns to check
- `sVals: any[]` - list of values to check against
- `cols: string[]` - list of columns to get
#### Returns
- `successful: boolean`
- `r: string|table` - Selected rows OR error message

---

### `put`
```lua
DBConnector:put(table: string, sCols: string[], sVals: any[], dCols: string[], dVals: any[]): boolean, boolean|string
```
Put data into the database
#### Parameters
- `table: string` - table name
- `sCols: string[]` - list of selector columns
- `sVals: any[]` - list of selector values
- `dCols: string[]` - list of set columns
- `dVals: any[]` - list of set values
#### Returns
- `successful: boolean`
- `r: boolean|string` - Put return OR error message

---

### `insert`
```lua
DBConnector:insert(table: string, cols: string[], vals: any[]): boolean, boolean|string
```
Insert a new row
#### Parameters
- `table: string` - table name
- `cols: string[]` - data column names
- `vals: any[]` - data column values
#### Returns
- `successful: boolean`
- `r: boolean|string` - Insert valid OR error message

---

### `exists`
```lua
DBConnector:exists(table: string, cols: string[], vals: any[]): boolean, boolean|string
```
Check if a row exits with selector
#### Parameters
- `table: string` - table name
- `cols: string[]` - selector column names
- `vals: any[]` - selector column values
#### Returns
- `successful: boolean`
- `r: boolean|string` - Row exists OR error message

---

### `run`
```lua
DBConnector:run(command: string): boolean, string|table
```
Run an [SQL](https://github.com/peterOS-pgm-get/netdb/wiki/NetDBSQL) style command
#### Returns
- `successful: boolean`
- `r: string|table` - Command return OR error message

---

## Classes

### `DBUserCredentials`

| Field | Description |
|-------|-------------|
| `name: string` | Username |
| `password: string` | Plaintext password |