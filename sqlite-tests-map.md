# SQLite Test Map

1. Use branch 'sql'
2. Build tarantool by<br>
cmake .<br>
make<br>

## How to run tests
python test-run.py tcl/select1 //run select1.test.lua<br>
python test-run.py select1 select3 where3 //run select1.test.lua, select3.test.lua, where3.test.lua<br>
python test-run.py tcl/select* //run all tcl/select tests<br>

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

### 4404 from 37706 unique tests


select1.test.lua - selectG.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
 37505 |      180     |      14

where.test.lua - whereK.test.lua, wherelimit.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
  4531 |      140     |       121

view.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
  50   |      39      |      4

join.test.lua - join6.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
  262  |      6       |      9


fuzz1.test.lua - fuzz3.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
  64   |      10      |      5009
5000 - it is one test with 5000 various parameters

## Found errors
1. create table as select is not supported. Need to edit parser for allowing to set primary key at the end of create table as select.
2. view yet is not supported.
3. segfault on very long "select union select union select union ..." in function sqlite3Select.
4. tarantool can't save COLLATE NOCASE.
5. TRIGGERs while are not supported.
6. CONSTRAINT not supported
7. Incorrect view column names  (view-3.3.3)
8. Check count of column on select (view-3.3.6)
9. No query solution on select (view 3.4)
10. Nocase don't (view-11.1)
11. Do not work temp views (view-14.1)
12. Smth do not clear with DROP TABLE and DROP VIEW (view-18.1)
13. Inserting in tables with names 'tbooking' and 'parent1' sometimes fails and only not in lldb.
14. OR optimization is not applied for 'WHERE ..=.. OR ..=..' where all columns are indexed.
15. Very strange error in whereB.sqlite.test - segfault on third CREATE INDEX t2b .... Debug shows that its SIndex->pTable is corrupted.
16. integrity_check - segfaults
17. BEGIN, COMMIT, ROLLBACK sometimes fails


