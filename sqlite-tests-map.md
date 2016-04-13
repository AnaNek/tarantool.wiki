# SQLite Test Map
Okay | Must be okay | Can't be okay
-----|--------------|-----------------
 360 |      21      |       3

## Found errors
1. incorrect blob interpretation. Need to rewrite sqlite tables initialization.
2. double type is not supported. Solution same as in 1.
3. create table as select is not supported. Need to edit parser for allowing to set primary key at the end of create table as select.
