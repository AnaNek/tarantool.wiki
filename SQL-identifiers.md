For more details see tests in folder `test/saql-tap`:
- `identifier_case.test.lua`
- `identifier_characters.test.lua`

Related issues: #2123, #2126, 2914

### In short:
- *identifiers* are names of different staff (tables, columns...)
- non delimited _(not surrounded with quotes)_ identifier is first converted to the UPPER-CASE and then acts as a delimited one


# Identifiers in Tarantool SQL
The main principles of identifier mechanics were taken from ANSI ISO 2003 standard.

## Identifiers in Tarantool SQL
List of identifiers:
1. table/view names
2. column names
3. function names
4. pragma parameters (like "UTF-8") (they also can work as strings)
5. collation names (except of `binary`)
6. trigger names

Not identifiers:
1. strings, blobs (e.g. select 'cat', RAISE(ERROR, 'error text'))
2. vriables (e.g. :my_variable)

### Rules that identifiers follow

Identifiers follow the common set of syntax rules:
1. they are delimited with ", or not delimited at all
2. comparison with respect to case (see below) 

#### Delimiters
Anything that delimited with " (double quote) is considered to be identifier
Anything that not delimited could be an identifier or a keyword.
**Note 1**: ' (quote) is used only for delimiting strings and blobs, so it is more or less obvious what this snippet does:
```
create table a("a" primary key)
insert into a values('a')
select * from a where "a" == 'a'
```
**Note 2**: creation of identifiers with " in its name performed from SQL console like this "ab""c" -> ab"c (according to ANSI ISO)

#### Reserved keywords
**Note 3**As said before, anything that is not delimited can be an identifier or a keyword. However, if you try to use reserved keyword from the list below as an identifier, SQL will raise you an error.

```
all,         alter,          analyze,        and,                 any,
as,          asc,            asensitive,     begin,               between,
binary,      by,             call,           case,                char,
character,   check,          collate,        column,              commit,
condition,   connect,        constraint,     create,              cross,
current,     current_date,   current_time,   current_timestamp,   current_user,
cursor,      date,           decimal,        declare,             default,
delete,      dense_rank,     desc,           describe,            deterministic,
distinct,    double,         drop,           each,                else,
elseif,      end,            escape,         except,              exists,
explain,     fetch,          float,          for,                 foreign,
from,        function,       get,            grant,               group,
having,      if,             immediate,      in,                  index,
inner,       inout,          insensitive,    insert,              integer,
intersect,   into,           is,             iterate,             join,
leave,       left,           like,           localtime,           localtimestamp,
loop,        match,          natural,        not,                 null,
of,          on,             or,             order,               out,
outer,       over,           partition,      pragma,              precision,
primary,     procedure,      range,          rank,                reads,
recursive,   references,     reindex,        release,             rename,
repeat,      replace,        resignal,       return,              revoke,
right,       rollback,       row,            row_number,          rows,
savepoint,   select,         sensitive,      set,                 signal,
smallint,    specific,       sql,            start,               system,
table,       then,           to,             transaction,         trigger,
union,       unique,         update,         user,                using,
values,      varchar,        view,           when,                whenever,
where,       while,          with
```

#### Comparition with respect to case
Comparition of identifiers also follow the ANSI ISO rules.

Each identifier does one of the following:
1. if it is delimited, it is compared case sensitive as it is
2. if it is not delimited, then it is cast to UPPER case on parse stage and then compared case sensitively
**Note 1**: only ASCII characters are converting to upper case by now
**Note 2**: Non-delimited identifiers in errors, result column names, system spaces occur in UPPER case as a result of uppercasing on parsing stage.
e.g.:
```
create table  a (b primary key) -- ok
create table  A (b primary key) -- "A" already exists, not ok
create table "A"(b primary key) -- "A" already exists, not ok
create table "a"(b primary key) -- ok
create table ю (b primary key) -- ok
create table Ю (b primary key) -- ok, as Ю is not ASCII character
```
**Note 3**: function name is treated the same way when you use sql_create_function:
```
box.internal.sql_create_function("func1", func1) -- would create "FUNC1"
box.sql.execute("select func1(1)") -- ok
box.sql.execute("select \"func1\"(1)") -- function not found, not ok
box.internal.sql_create_function("\"func1\"", func1) -- would create "func1"
box.sql.execute("select \"func1\"(1)") -- ok
```
see identifier_case.test.lua for more examples

#### Exceptions from the rule
Those examples work different from the general rule and can confuse you (known bugs):

First: expressions in result column names
In such query `select a from b` you receive column "A" in result set
BUT
In such query `select a+1 from b` you receive column "a+1" in result set, "a" is not cast to upper case because in general case it is a quite hard task and we (and all other DB) do not do this

Second: virtual tables ordered columns
In case or such query `create view a(a desc) ...` you will receive an error `"a" can not...`, where "a" is mentioned in a LOWER case because it is thrown in very early stage of parsing and it still is not converted to UPPER case.