# Module `netdb`

NetDB module

Logs to `/home/.pgmLog/netdb.log`

## Functions
| Signature | Return | Description |
|-----------|--------|-------------|
| [`setup()`](#setup) | `boolean` | Setup NetDB module |
| [`open(server: string\|NetAddress, db: string, port: integer?)`](#open) | `DBConnector?` | Open a connection to a networked NetDB server |
| [`server.start()`](#serverstart) | `boolean` | Starts the NetDB server |
| [`server.updateIndex()`](#serverupdateIndex) | `nil` | Updates the index file |
| [`server.loadDb(database: string)`](#serverloadDb) | `table?` | Load a database by name |
| [`server.saveDb(database: string, db: table)`](#serversaveDb) | `boolean` | Saves a database |
| [`server.get(database: string, tableName: string, sCols: string[]?, sVals: any[]?, cols: string[]?)`](#serverget) | `boolean, table\|string` | Get data from the database |
| [`server.put(database: string, tableName: string, sCols: string[], sVals: any[], dCols: string[], dVals: any[])`](#serverput) | `boolean, string` | Put data into the database |
| [`server.insert(database: string, tableName: string, cols: string[], vals: any[])`](#serverinsert) | `boolean, string` | Insert a new row into the table |
| [`server.exists(database: string, tableName: string, cols: string[], vals: any[])`](#serverexists) | `boolean, boolean\|string` | Check if a row matching selector exists |
| [`server.delete(database: string, tableName: string, sCols: string[], sVals: any[])`](#serverdelete) | `boolean, string` | Delete data from the database |
| [`server.listDbs()`](#serverlistDbs) | `boolean, string[]\|string` | List all databases |
| [`server.listTables(database: string)`](#serverlistTables) | `boolean, table\|string` | List tables in database |
| [`server.createDatabase(name: string)`](#servercreateDatabase) | `boolean, string` | Create a database |
| [`server.createTable(database: string, name: string)`](#servercreateTable) | `boolean, string` | Create a table |
| [`server.hasDb(database: string)`](#serverhasDb) | `boolean` | Returns if a database exists with name |
| [`server.getArgs(cmd: string)`](#servergetArgs) | `table` | **INTERNAL** Split command string into arguments |
| [`server.splitKv(arr: any)`](#serversplitKv) | `table?, table?` | **INTERNAL** Splits KV argument into separate lists |
| [`server.run(database: string, cmd: string)`](#serverrun) | `boolean, any[]\|any\|string` | Run SQL style commands(s) |
| [`server.execute(database: string, args: table)`](#serverexecute) | `boolean, any\|string` | **INTERNAL** Run an SQL style command |
| [`server.getUsers()`](#servergetUsers) | `string\|table` | Get all users in database |
| [`server.addUser(name: string, password: string)`](#serveraddUser) | `boolean, string` | Add a user to the database |
| [`server.setUserPassword(name: string, password: string)`](#serversetUserPassword) | `boolean, string` | Set password of user |
| [`server.setUserPerms(name: string, perms: string)`](#serversetUserPerms) | `boolean, string` | Set permissions of user |
| [`server.setUserAccess(name: string, access: string)`](#serversetUserAccess) | `boolean, string` | Set database access of user |
| [`server.setUserOrigin(name: string, origin: string)`](#serversetUserOrigin) | `boolean, string` | Set origin policy of user |

## Variables
| Variable | Description |
|----------|-------------|
| `isSetup: boolean` | If netdb has been setup yet |
| [`config: table`](#config) | NetDB config |

## Classes

[`DBUser`](#DBUser)

# Detail

## Functions

### `setup`
```lua
netdb.setup(): boolean
```
Setup NetDB module
#### Returns
- `success: boolean`

---

### `open`
```lua
netdb.open(server: string|NetAddress, db: string, port: integer?): DBConnector?
```
Open a connection to a networked NetDB server
#### Parameters
- `server: string|NetAddress` - Server hostname or IP address, set to 'localhost' for local db
- `db: string` - Database name
- `port: integer?` - *OPTIONAL.* Connection port (Defaults to 10031 or [`netdb.config.port`](#config))
#### Returns
- `connection: DBConnector?` - Connection created OR `nil` on connection failure

---

### `server.start`
```lua
netdb.server.setup(): boolean
```
Starts the NetDB server
#### Returns
- `started: boolean` - If the startup was successful

### `server.updateIndex`
```lua
netdb.server.updateIndex(): nil
```
Updates the index file

---

### `server.loadDb`
```lua
netdb.server.loadDb(database: string): table?
```
Load a database by name
#### Parameters
- `database: string` - Database name
#### Returns
- `db: table?` - The database OR `nil` on failure

---

### `server.saveDb`
```lua
netdb.server.saveDb(database: string, db: table): boolean
```
Saves a database
#### Parameters
- `database: string` - Database name
- `db: table` - Database
#### Returns
- `success: boolean` - If the database was saved

---

### `server.get`
```lua
netdb.server.get(database: string, tableName: string, sCols: string[]?, sVals: any[]?, cols: string[]?): boolean, table|string
```
Get data from the database
#### Parameters
- `database: string` - Database name
- `tableName: string` - Table name
- `sCols: string[]?` - *OPTIONAL.* List of selector columns
- `sVals: any[]?` - *OPTIONAL.* List of selector values
- `cols: string[]?` - *OPTIONAL.* List of columns to get
#### Returns
- `success: boolean`
- `rsp: table|string` - List of rows matching selector OR error description

---

### `server.put`
```lua
netdb.server.put(database: string, tableName: string, sCols: string[], sVals: any[], dCols: string[], dVals: any[]): boolean, string
```
Put data into the database
#### Parameters
- `database: string` - Database name
- `tableName: string` - Table name
- `sCols: string[]` - List of selector columns
- `sVals: any[] ` - List of selector values
- `dCols: string[]` - List of data columns to set
- `dVals: any[]` - List of values to set columns to
#### Returns
- `success: boolean`
- `rsp: string` - `'<#> rows updated'` OR error description

---

### `server.insert`
```lua
netdb.server.insert(database: string, tableName: string, cols: string[], vals: any[]): boolean, string
```
Insert a new row into the table
#### Parameters
- `database: string` - Database name
- `tableName: string` - Table name
- `sCols: string[]` - List of columns to set for the new row
- `sVals: any[] ` - List of data from columns
#### Returns
- `success: boolean`
- `rsp: string` - `'Row inserted'` OR error description

---

### `server.exists`
```lua
netdb.server.exists(database: string, tableName: string, cols: string[], vals: any[]): boolean, boolean|string
```
Check if a row matching selector exists
#### Parameters
- `database: string` - Database name
- `tableName: string` - Table name
- `sCols: string[]` - List of selector columns
- `sVals: any[] ` - List of selector values
#### Returns
- `success: boolean`
- `rsp: boolean|string` - If a row existed OR error description

---

### `server.delete`
```lua
netdb.server.delete(database: string, tableName: string, sCols: string[], sVals: any[]): boolean, string
```
Delete data from the database
#### Parameters
- `database: string` - Database name
- `tableName: string` - Table name
- `sCols: string[]` - List of selector columns
- `sVals: any[] ` - List of selector values
#### Returns
- `success: boolean`
- `rsp: string` - `'<#> rows deleted'` OR error description

---

### `server.listDbs`
```lua
netdb.server.listDbs(): boolean, string[]
```
List all databases
#### Returns
- `success: boolean` - `true`
- `dbs: string[]` - List of databases

---

### `server.listTables`
```lua
netdb.server.listTables(database: string): boolean, string[]|string
```
List tables in database
#### Parameters
- `database: string` - Database name
#### Returns
- `success: boolean`
- `dbs: string[]|string` - List of tables OR error string

---

### `server.createDatabase`
```lua
netdb.server.createDatabase(name: string): boolean, string
```
Create a database
#### Parameters
- `name: string` - Database name
#### Returns
- `success: boolean`
- `dbs: string` - ``'Database `<name>` created'`` OR error string

---

### `server.createTable`
```lua
netdb.server.createTable(database: string, name: string): boolean, string
```
Create a table
#### Parameters
- `database: string` - Database name
- `name: string` - Table name
#### Returns
- `success: boolean`
- `dbs: string` - ``'Table `<name>` created'`` OR error string

---

### `server.hasDb`
```lua
netdb.server.hasDb(database: string): boolean
```
Returns if a database exists with name
#### Parameters
- `database: string` - Database name
#### Returns
- `exists: boolean`

### `server.getArgs`
```lua
netdb.server.getArgs(cmd: string): table
```
**INTERNAL** Split command string into arguments, including separating commands on `;`

---

### `server.splitKv`
```lua
netdb.server.splitKv(arr: any): table?, table?
```
**INTERNAL** Splits KV argument into separate lists

---

### `server.run`
```lua
netdb.server.run(database: string, cmd: string): boolean, any[]|any|string
```
Run [SQL](https://github.com/peterOS-pgm-get/netdb/wiki/NetDBSQL) style command(s) on the server
#### Parameters
- `database: string` - Database name
- `cmd: string` - SQL style command (can contain `;` for separating commands)
#### Returns
- `success: boolean`
- `result: any[]|any|string` - List of results from every command (not enclosed if single command) OR first error message

---

### `server.execute`
```lua
netdb.server.execute(database: string, args: table): boolean, any|string
```
**INTERNAL** Run an SQL style command
#### Parameters
- `database: string` - Database name
- `args: table` - Command arguments
#### Returns
- `success: boolean`
- `result: any|sting` - Command return OR error message

---

### `server.getUsers`
```lua
netdb.server.getUsers(): table|string
```
Get all users in database
#### Returns
- `rsp: table|string` - List of users OR error message

---

### `server.addUser`
```lua
netdb.server.addUser(name, password): boolean, string
```
Add a user to the database
#### Parameters
- `name: string` - New username
- `password: string` - Password for new user
#### Returns
- `success: boolean`
- `rsp: table|string` - `'User added'` OR error message

---

### `server.setUserPassword`
```lua
netdb.server.setUserPassword(name, password): boolean, string
```
Set the password of a user
#### Parameters
- `name: string` - User name
- `password: string` - New password
#### Returns
- `success: boolean`
- `rsp: table|string` - `'Password changed'` OR error message

---

### `server.setUserPerms`
```lua
netdb.server.setUserPerms(name, perms): boolean, string
```
Set the permissions of a user
#### Parameters
- `name: string` - User name
- `perms: string` - New permissions
#### Returns
- `success: boolean`
- `rsp: table|string` - `'Perms changed'` OR error message

---

### `server.setUserAccess`
```lua
netdb.server.setUserAccess(name, access): boolean, string
```
Set the database access of a user
#### Parameters
- `name: string` - User name
- `access: string` - New database access
#### Returns
- `success: boolean`
- `rsp: table|string` - `'Access changed'` OR error message

---

### `server.setUserOrigin`
```lua
netdb.server.setUserOrigin(name, origin): boolean, string
```
Set the origin policy of a user
#### Parameters
- `name: string` - User name
- `access: string` - New origin policy
#### Returns
- `success: boolean`
- `rsp: table|string` - `'Origin changed'` OR error message

---


## Variables

### `config`
NetDB config, read from `/home/.appdata/netdb/netdb.cfg` if present.

#### Fields
| Field | Default | Description |
|-------|---------|-------------|
| `isServer: boolean` | `false` | If server should be started on setup |
| `port: integer` | `10031` | Default port for NetDB |
| `server: table` | - | Server config |
| `server.root: string` | `'/home/netdb/'` | Root path for storing databases |
| `server.index: string` | `'index.json'` | Name of index file under root |
| `server.port: integer` | `10031` | Port for server |
| `server.serverdb: string` | `'netdb'` | Name of database for internal use |
| `server.userCtrl: boolean` | `false` | If the server requires user authentication for remote access |

## Classes

### `DBUser`

Internal class

#### Instance Fields

| Field | Description |
|-------|-------------|
| `name: string` | User name |
| `password: string` | Password hash (SHA256) |
| `access: {string: boolean}` | Databases the user can access |
| `origin: {string: boolean}` | Where the user can connect from |
| `perms: {string: boolean}` | Method permissions |

#### Instance Functions

| Signature | Return | Description |
|-----------|--------|-------------|
| `canAccess(database: string)` | `boolean` | Returns if the user can access the specified database |
| `validOrigin(origin: string)` | `boolean` | Checks if the specified origin is valid for the user (String IP or HW address) |
| `hasPerm(perm: string)` | `boolean` | Checks if the user has the specified method permission |

#### Static functions

| Signature | Return | Description |
|-----------|--------|-------------|
| `parse(user: table)` | `DBUser` | Converts database return to DBUser |