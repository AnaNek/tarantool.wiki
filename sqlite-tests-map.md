# SQLite Test Map

## How to run tests
1. Build sqlite: cd TARANTOOL_HOME/third_party/sqlite/ && make && make testfixture
2. Build tarantool with sqlite: cd TARANTOOL_HOME/ && make
3. Prepare to run tests: cd TARANTOOL_HOME/test <br>
Then edit tcl/tclselect1.test.lua by writing here:<br>
local arg1 = ffi.cast('char *', "./select1.test")<br>
test file that you want to run. Example:<br>
local arg1 = ffi.cast('char *', "./select1.sqlite.test") or<br>
local arg1 = ffi.cast('char *', "./where.sqlite.test")
4. Run this test file: python test-run.py tclselect1.test.lua.

For running another test file you must edit tclselect1.test.lua again.

## How to work from console
1. same
2. same
3. run TARANTOOL_HOME/src/tarantool
4. In console:<br>
box.cfg{log_level=7}<br>
r = require('sql')<br>
c = r.connect('my_table') //here you can write any name<br>
c:execute('create table t1(a int primary key, b int, c int, d int);')<br>
c:execute('INSERT INTO t1 VALUES(1,2,3,4);')<br>
c:execute('INSERT INTO t1 VALUES(2,3,4,5);')<br>
c:execute('INSERT INTO t1 VALUES(3,4,5,6);')<br>
c:execute('INSERT INTO t1 VALUES(4,5,6,7);')<br>
c:execute('INSERT INTO t1 VALUES(5,6,7,8);')<br>
c:execute('CREATE INDEX t1b ON t1(b); CREATE INDEX t1c ON t1(c);')<br>
c:execute('SELECT a FROM t1 WHERE b=3 OR c=6')<br>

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



