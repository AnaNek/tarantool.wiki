# SQLite Test Map

1. Use branch 'sql'
2. Build tarantool by<br>
cmake .<br>
make<br>

## How to run tests
1. Choose any test file in test/tcl, those name is like "*.sqlite.test"
2. Prepare to run this test:<br>
2.1. Edit tcl/tcltestrunner.test.lua by writing here:<br>
local arg1 = ffi.cast('char *', "./select1.sqlite.test")<br>
test file that you want to run. Example:<br>
local arg1 = ffi.cast('char *', "./select4.sqlite.test") or<br>
local arg1 = ffi.cast('char *', "./where.sqlite.test") ...
4. Run this test file: python test-run.py tcltestrunner.test.lua.

For running another test file you must edit tcltestrunner.test.lua again.

## How to work from console
1. Run TARANTOOL_HOME/src/tarantool
2. In console:<br>
box.cfg{log_level=7}<br> //or any log level that you want
r = require('sql')<br>
c = r.connect('my_table') //here you can write any name, it is not using now<br>
c:execute('create table t1(a int primary key, b int, c int, d int);')<br>
c:execute('INSERT INTO t1 VALUES(1,2,3,4);')<br>
c:execute('INSERT INTO t1 VALUES(2,3,4,5);')<br>
c:execute('INSERT INTO t1 VALUES(3,4,5,6);')<br>
c:execute('INSERT INTO t1 VALUES(4,5,6,7);')<br>
c:execute('INSERT INTO t1 VALUES(5,6,7,8);')<br>
c:execute('CREATE INDEX t1b ON t1(b); CREATE INDEX t1c ON t1(c);')<br>
c:execute('SELECT a FROM t1 WHERE b=3 OR c=6')<br>

That is in c:execute(...) method you can execute sql queries.<br>
For explicit access to any index in sql query (for example in 'indexed by' expression) you must use name in following format:<br>
<space_id>_<index_id>_<index_name><br>
For example:<br>
c:execute('create table t1 (a primary key, b)')<br>
c:execute('create index idx1 on t1(b)')<br>
c:execute('drop index "527_1_idx1"') //it is working if id of space 't1' is 527 and id of index 'idx1' is one. You can check this in spaces _space and _index.

## Tests coverage

select1.sqlite.test - select9.sqlite.test,
selectA.sqlite.test - selectG.sqlite.test

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
 37381 |      272     |      44

where.sqlite.test, where2.sqlite.test - where7.sqlite.test

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
  2469 |      367     |       70

view.sqlite.test

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
  44   |      37      |       10


## Found errors
1. incorrect blob interpretation. Need to rewrite sqlite tables initialization.
2. double type is not supported. Solution same as in 1.
3. create table as select is not supported. Need to edit parser for allowing to set primary key at the end of create table as select.
4. view yet is not supported.
5. segfault on very long "select union select union select union ..." in function sqlite3Select.
6. in some tests in 'select order by' is not choosing index that can help with order by.
7. tarantool can't save COLLATE NOCASE.
8. TRIGGERs while are not supported.
9. NOT NULL, CONSTRAINT, PRIMARY KEY (..., ...) - error with one of this statements.
10. Incorrect view column names  (view-3.3.3)
11. Check count of column on select (view-3.3.6)
12. No query solution on select (view 3.4)
13. Not full data in select result (vew-8.1)
14. Nocase don't (view-11.1)
15. Do not work temp views (view-14.1)
16. Smth do not clear with DROP TABLE and DROP VIEW (view-18.1)
17. Inserting in tables with names 'tbooking' and 'parent1' sometimes fails and only not in lldb.
18. Error with inserting negative numbers as numbers. But working, if inserting as blob.
19. OR optimization is not applied for 'WHERE ..=.. OR ..=..' where all columns are indexed.
20. Very strange error in whereB.sqlite.test - segfault on third CREATE INDEX t2b .... Debug shows that its SIndex->pTable is corrupted.



