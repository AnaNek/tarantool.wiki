# Removing sqlite btree from tarantool

## Problem 
We store main data in the tarantool engine (memtx), but there are also ephemeral tables, which are used to perform intermediate calculations (such as sort, distinct, join...). These calculations are performed using sqlite native btree structure.
There are several reasons why do we want to get rid of sqlite native btree:
1. Maintain two code bases (tarantool trees and sqlite trees)
2. Maintain two api bases (there are many engine-specific crutches in sqlite)
...

## Solutions

### Replace btree index with a special temporary engine
The idea is that we implement new temp engine which does not persist and does not support transactions.
Implementation is the following: creative copy-paste from memtx.
#### Advantages of this particular solution
1. It is relatively simple to implement (creative copy-paste).
2. It gives the ability to create secondary indexes in tables of that kind.
3. It will allow us to use space api for both: temp tables and ordinary tables.
#### Disadvantages of this particular solution
1. It does not use disc cache for temp tables in comparison to sqlite's btree.