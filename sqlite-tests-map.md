# SQLite Test Map

1. Use branch 'sql'
2. Build tarantool by<br>
cmake .<br>
make<br>

## How to run tests
python test-run.py tcl/select1 //run select1.test.lua<br>
python test-run.py select1 select3 where3 //run select1.test.lua, select3.test.lua, where3.test.lua<br>
python test-run.py tcl/select* //run all tcl/select tests<br>

## How to add tests
Create file "my_test.test.lua"<br>
Run "./prepare_tcltest my_test"<br>
Run your test: python test-run.py tcl/my_test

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

### ~22391 from 37706 unique tests (~59%)

Must be okay at all: ~4051<br>
Okay at all: ~13001<br>
Useful coverage: ~76%<br>

8_3_names.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
  0    |      0       |      19


affinity2.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
  11   |      0       |      0

aggerror.test.lua, aggnested.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
  15   |      7       |      0

alias.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
  0    |      0       |      0

alter1.test.lua - alter4.test.lua, altermalloc.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
  34   |    100       |      127

amatch1.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
  0    |      0       |      8

analyze1.test.lua - analyzeF.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
  3    |      386     |      56

async1.test.lua - async5.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
  0    |      0       |      47

atof1.test.lua

 Okay    | Must be okay | Can't be okay
---------|--------------|-----------------
    2    |      0       |      0

attach1.test.lua - attach4.test.lua, attachmalloc.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
    0  |      0       |      207

auth1.test.lua - auth3.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
    0  |      0       |      365

autoinc.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
  0    |      49      |      29

autoindex1.test.lua - autoindex5.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
    9  |      15      |      5

autovacuum.test.lua, autovacuum_ioerr.test.lua, avtrans.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
    0  |      0       |      190

backcompat.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
    0  |      0       |      52

backup1.test.lua - backup5.test.lua, backup_ioerr.test.lua, backup_malloc.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
    0  |      0       |      149

badutf1.test.lua, badutf2.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
   80  |      0       |      0

between.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
   12  |      0       |      0

bigfile1.test.lua, bigfile2.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |      0       |      19

bigrow1.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
   61  |      3       |      0

bigsort1.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |      0       |      2

bind.test.lua, bindxfer.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
   98  |      16      |      0

bitvec.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
 181   |      0       |      0

blob.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
  21   |      3       |      0


boundary1.test.lua - boundary4.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
6367   |      195     |      0


btree01.test.lua, btree02.test.lua, btreefaultsim.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
  0    |      0       |      12

busy.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
  7    |      2       |      0

cache.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
 138   |      52      |      0

capi1.test.lua - capi3.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |      0       |      470

cast.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
   93  |      0       |      0

check.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |      71      |      0

close.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
   11  |      0       |      0

closure01.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |      0       |      18

coalesce.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
   10  |      0       |      0

collate1.test.lua - collateA.test.lua, colmeta.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |      506     |      0

colname.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
   26  |      12      |     14

conflict.test.lua, conflict2.test.lua, conflict3.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |      190     |      0

contrib01.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
   4   |      0       |      0

corrupt.test.lua, corrupt2.test.lua - corruptJ.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |      0       |      244

cost.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |      0       |      12

count.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
   21  |      0       |      10

coveridxscan.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
   3   |      0       |      10

crash.test.lua, crash2.test.lua - crash8.test.lua, crashM.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |      0       |      97

createtab.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
    0  |      0       |      19

cse.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
  119  |      0       |      0

ctime.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
    0  |      0       |      28

date.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
   291 |      0       |      0

dbstatus.test.lua, dbstatus2.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
    0  |      0       |      30

default.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
    0  |      13      |      0

delete.test.lua, delete2.test.lua - delete4.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
   15  |      3       |      64

descidx1.test.lua - descidx3.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
    0  |      93       |      0

diskfull.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
    0  |      0       |      5

distinct.test.lua, distinctagg.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
   29  |      36      |      2

e_blobbytes.test.lua, e_blobclose.test.lua, e_blobopen.test.lua, e_blobwrite.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
    0  |      0       |      138

e_changes.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |      27      |      0

e_createtable.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
   25  |      63      |      73

e_delete.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
   6   |      13      |      7

e_droptrigger.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |      12      |      0

e_dropview.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |      38      |      0

e_expr.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
 406   |      1       |      0

e_fkey.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |     359      |      0

e_fts3.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |      0       |      188

e_insert.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |      23      |      0

e_reindex.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |      0       |      113

e_resolve.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |      0       |      29

e_select1, e_select2.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
 163   |      18      |      4

e_totalchanges.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |      28      |      0

e_update.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |      0       |      39

e_uri.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |      0       |      18

e_vacuum.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |      0       |      40

e_wal, e_walauto, e_walckpt, e_walhook.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |      0       |      122

enc1 - enc4.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
   41  |      3       |      63

eqp.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
   51  |      26      |      1

errmsg.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
   8   |      4       |      0

eval.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
   4   |      5       |      0

exclusive, exclusive2.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |      0       |      80

exec.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
   3   |      0       |      1

exists.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |      18      |      0

expr.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |      536     |      0

extension01.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |      0       |      1

extraquick.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |      0       |      0

fallocate.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |      0       |      16

filectrl, filefmt.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |      0       |      32

fkey1 - fkey8, fkeymalloc.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |    515       |      7

format4.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |      0       |      3

fts*.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |      0       |      1922

fuzz1.test.lua - fuzz3.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
  0    |      74      |      0

join.test.lua - join6.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
  262  |      6       |      9


select1.test.lua - selectG.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
   822 |      180     |      14

where.test.lua - whereK.test.lua, wherelimit.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
  2543 |      140     |       121

view.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
  50   |      39      |      4


## Found errors
1. create table as select is not supported. Need to edit parser for allowing to set primary key at the end of create table as select.
2. view yet is not supported.
3. segfault on very long "select union select union select union ..." in function sqlite3Select.
4. tarantool can't save COLLATE.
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
17. BEGIN, COMMIT, ROLLBACK are not supported
18. ALTER is not supported
19. DEFAULT values is not supported
20. CHECK is not supported
21. INSERT OR IGNORE/REPLACE/FAIL/ABORT/ROLLBACK/BEGIN/COMMIT are not supported
22. sqlite3_changes not working

