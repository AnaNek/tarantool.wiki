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

### ~32686 from 37706 unique tests (~86%)

Must be okay at all: ~4942<br>
Okay at all: ~18578<br>
Useful coverage: ~80%<br>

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

full.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |      0       |      0

func.test.lua - func5.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
  562  |      45      |      6

fuzz1.test.lua - fuzz3.test.lua, fuzz-oss1.test.lua, fuzzer1.test.lua, fuzzerfault.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
  0    |      76      |      83

hexlit.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
   5   |      0       |      0

hook.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |      0       |     32

icu.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |     10       |      0

in1.test.lua - in5.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
 194   |      18      |      11

incrblob.test.lua - incrblob4.test.lua, incrblob_err,fault,vacuum_ioerr,corrupt,vacuum,vacuum2,vacuum3

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |      0       |      339

index1.test.lua - index7.test.lua, indexedby.test.lua, indexexpr.test.lua, indexfault.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
  169  |      77      |      126

init.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |      0       |      9

insert1.test.lua - insert5.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
   38  |      112     |      10

instr.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
  66   |      0       |      0

intarray.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |      0       |      9

interrupt.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |      0       |      16

intpkey.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
   48  |     21       |      24

io.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |      0       |      52

ioerr.test.lua - ioerr6.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |      0       |      49

join.test.lua - join6.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
  262  |      6       |      9

journal1.test.lua - journal3.test.lua, jrnlmode.test.lua - jrnl3.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |      0       |      149

json101.test.lua, json102.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |      0       |      102

keyword1.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
 117   |      0       |      0

lastinsert.test.lua, laststmtchanges.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |      0       |      61

like.test.lua - like3.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
  354  |     76       |      0

limit.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
 101   |      3       |      18

loadext.test.lua - loadext2.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |      0       |      42

lock.test.lua - lock7.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |      0       |      127

lookaside.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |      0       |      20

main.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |      0       |      98

malloc.test.lua, malloc3.test.lua - mallocL.test.lua, mallocAll.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |      0       |      217

manydb.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |      0       |      3

mem5.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |      0       |      4

memdb.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |      0       |      33

memleak.test.lua, memsubsys1.test.lua, memsubsys2.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |      0       |      59

minmax.test.lua - minmax4.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
 181   |      25      |      27

misc.test.lua - misc8.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
 126   |      67      |      84

misuse.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |      0       |      24

mmap1.test.lua - mmap3.test.lua, mmapfault.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |      0       |      37

multiplex.test.lua - multiplex4.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |      0       |      153

mutex1.test.lua, mutex2.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |      0       |      34

nan.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
  43   |      0       |      4

nolock.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |      0       |      18

notify1.test.lua - notify3.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |      0       |      89

notnull.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |      69      |      0

null.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
   36  |      2       |      3

numcast.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
   3   |      0       |      0

offset1.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
  23   |      0       |      0

openv2.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |      0       |      6

oserror.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |      0       |      8

ovfl.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |      0       |      2

pager1.test.lua - pager4.test.lua, pagerfault.test.lua - pagerfault3.test.lua, pageropt, pagesize

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |      0       |      439

parser1.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |      0       |      7

pcache.test.lua, pcache2.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |      0       |      20

percentile.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |      0       |      24

permutations.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |      0       |      0

pragma.test.lua - pragma3.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |      0       |      257

printf.test.lua, printf2.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
 1216  |      0       |      0

progress.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |      0       |      11

ptrchng.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
  30   |      0       |      0

queryonly.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |      0       |      15

quick.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |      0       |      0

quota-glob.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
   2   |      0       |      0

quota.test.lua, quota2.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |      0       |      142

quote.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |      13      |      0

randexpr1.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
 2601  |      0       |      0

rbu.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |      0       |      0

rdonly.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |      0       |      2

regexp.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
   45  |      0       |      0

reindex.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |      0       |      19

resolver01.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
  26   |      1       |      0

rollback.test.lua, rollback2.test.lua, rollbackfault.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |     21       |      0

rowalloc.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |      0       |      6

rowhash.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |      0       |      7

rowid.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |      0       |      128

rtree.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |      0       |      0

savepoint.test.lua - savepoint7.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |      151     |      3

scanstatus.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |     63       |      0

schema.test.lua - schema5.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |      0       |      121

securedel.test.lua, securedel2.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |      0       |      19

select1.test.lua - selectG.test.lua

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
   822 |      180     |      14

server1.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |      0       |      18

shared.test.lua - shared4.test.lua, shared6.test.lua - sharedB.test.lua, shared_err.test.lua, sharedlock.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |      0       |      265

shell1.test.lua - shell5.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |      0       |      247

shortread1.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |      0       |      4

shrink.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |      0       |      3

sidedelete.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |      5       |      0

skipscan1.test.lua - skipscan3.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |     77       |      0

soak.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |      0       |      0

softheap1.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |      0       |      7

sort.test.lua - sort5.test.lua, sortfault.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
   67  |     35       |      0

speed1.test.lua - speed4.test.lua, speed4p.test.lua, speed4pexplain.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |     114      |      2

spellfix.test.lua, spellfix2.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |     0        |      55

sqldiff1.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |     0        |      2

sqllimits1.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |     0        |      125

stat.test.lua, statfault.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |     0        |      16

stmt.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |     0        |      10

subquery.test.lua, subquery2.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
  82   |     0        |      0

subselect.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
  27   |     0        |      0

substr.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
  53   |     5        |      0

subtype1.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
   4   |     0        |      0

superlock.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |     0        |      56

sync.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |     0        |      4

syscall.test.lua, sysfault.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |     0        |      34

tabfunc01.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |     0        |      20

table.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
  43   |     16       |      37

tableapi.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
  27   |     0        |      2

tableopts.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |     0        |      10

tclsqlite.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |     0        |      93

tempdb.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |     0        |      5

temptable.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |     0        |      65

temptrigger.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |     28       |      0

thread001.test.lua - thread005.test.lua, thread1.test.lua, thread2.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
   0   |     0        |      75

tkt*.test.lua

Okay   | Must be okay | Can't be okay
-------|--------------|-----------------
 102   |     16       |      19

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
23. "PRAGMA threads" is not supported
24. NULL in PRIMARY KEY
25. REPLACE is not supported

