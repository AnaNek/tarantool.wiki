Most rules could be inferred from identifier_case.test.lua.

# Identifiers

### Identifiers in Tarantool SQL
The main principles of identifier mechanics were taken from ANSI ISO 2003 standard.

Identifiers in Tarantool SQL are:
1. table/view names
2. column names
3. function names
4. pragma parameters (like "UTF-8") (they also can work as strings)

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