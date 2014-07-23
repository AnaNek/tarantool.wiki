#### Accessing SQL databases from Tarantool Lua

This has wiki page has been documented in the manual,
http://tarantool.org/doc/mpage/plugins.html

Tarantool supports a generic API to access external databases.
A connector for a specific product can be implemented as aserver plug-in.
At the time of writing, a PostgreSQL and MySQL drivers are implemented.
These drivers use the standard libraries to access PostgreSQL and MySQL:
libpq and libmysqlclient respectively.

# The API

## Global methods

### Connecting to the database (box.net.sql.connect)

```lua
  dbh = box.net.sql.connect(driver, host, port, user, password, database, cfg, ...)
```

The method accepts the following arguments:

1. `driver` - the driver to use (either `mysql` or `postgresql`)
1. `host`, `port`, `user`, `password`, `database` - connection properties.
It is also possible to connect to MySQL via a UNIX socket. In that case,
`host` must be set to `unix/` and `port` must provide a complete
path to the socket on the file system.
There is no UNIX socket support when connecting to PostgreSQL.
1. `cfg` - this argument contains connector options. It is a Lua
table with one or more of the following fields:
 * `raise` (default: `true`) - whether or not the library should throw
 a Lua error when a driver error happens.
1. `...` - the optional variadic argument may contain a list of SQL queries,
   which the driver runs right upon connect. These can be such settings as
   assignments of local variables, transaction properties, etc.
   For example, `SET NAMES utf8` in case of MySQL.

This method returns a database object which the rest of the API requires,
or raises an error. In case `raise` is set to false, it returns `nil` and a
string description of the error.

## Database handle methods

Once a connection is established, the following methods can be used
to work with the database:

### execute

The main method to execute statements.

```lua
   local rows, count, status = dbh:execute('SELECT * FROM users WHERE id > ?', 123)
```

Accepts the following arguments:

1. SQL-query. The query can contain placeholders (`?`, aka parameter
   markers), which will e replaced with the argumetns that follow the query
   string.
   In the example above, the resulting qurey will look like:
```sql
    SELECT * FROM users WHERE id > 123
```
1. Zero  or more placeholder values

In case the query has been executed successfully, the following is
returned:

* a Lua table with query results
* The number of rows affected (for example, the number of changed
rows, or the number of rows retuned by SELECT).
* string SQL statement execution state (PostgreSQL only)

In case of error, an error is raised, or, when errors are
banned in connection configuration, a tripplet:

 * `nil` - no execution results
 * -1
 * string representation of the error

### quote

Escape a string before appending it to an SQL statement:

```lua

   local sql = string.format('SELECT * FROM users WHERE id > %s', dbh:quote(123))
   dbh:execute(sql)
```

### quote_ident

Escape a string which will server as an SQL identifier in a statement (for
example, as a table or column name).

### ping (calls `execute` under the hood)

Check if the connection to the database is alive. Returns true/false
meaning that the connection is alive/is dead respectively.

```lua
  if not dbh:ping() then
     dbh = box.net.connect('mysql', host, port, user, password, db)
  end
```

### select (a wrapper around `execute`)

Executes a statement, which returns a data set. Returns a Lua table with 
results or raises an error. With exceptions turned off, returns
`nil` in case of error.

```lua
  local users = dbh:select('SELECT * FROM users')
  for i, user in pairs(users) do
    print(user.name, ' ', user.surname)
  end
```

### single (a wrapper around execute`)

Executes a query, which may return 0 or 1 row.

```lua
  local user = dbh:single('SELECT * FROM users WHERE id = ?', 123)
  print(user.name, ' ', user.surname)
```

Should the result containmore than one row, an error is raised.

### perform (a wrapper around `execute`)

Executes a query but does not return any data. If the query returns
a data set, it is ignored. Returns the number
of affected rows. 

### begin_work (a wrapper around `execute`)

Starts a transaction. Is the same as `dbh:perform('BEGIN')`.

### commit (a wrapper around `execute`)

Ends the transaction. Is the same as `dbh:perform('COMMIT')`.

### rollback (a wrapper around `execute`)

Ends the transaction and rolls back all its changes. 
Is the same as `dbh:perform('ROLLBACK')`.

### txn

`txn()` is for working with transactions using paradigms of functional
programming. 

Does the following:

1. Turns on exceptions (regardless of `raise` setting in connection
configuration)
1. Starts a transaction
1. Executes the function passed inas an argument
1. If the function executes successfully, commits the transaction
and returns `true`
1. If the function or one of SQL statements it executes raises an error,
   rolls back the transaction and returns `false` along with the error
   message.
1. Restores the original exception handling settings.
