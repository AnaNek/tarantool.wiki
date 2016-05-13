# SQLite Test Map

select1.sqlite.test - select9.sqlite.test,
selectA.sqlite.test - selectG.sqlite.test

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
 37381 |      272     |      44

where.sqlite.test, where2.sqlite.test - where6.sqlite.test

 Okay  | Must be okay | Can't be okay
-------|--------------|-----------------
  452  |      19      |       69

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
6. sometimes segfault on finish_test.
7. views don't work.
8. in some tests in 'select order by' is not choosing index that can help with order by.
9. tarantool can't save COLLATE NOCASE.
10. TRIGGERs while are not supported.
11. NOT NULL, CONSTRAINT, PRIMARY KEY (..., ...) - error with one of this statements.
12. "select ... where ... = .... order by ... DESC" is not working.
13. Incorrect view column names  (view-3.3.3)
14. Check count of column on select (view-3.3.6)
15. No query solution on select (view 3.4)
16. Not full data in select result (vew-8.1)
17. Nocase don't (view-11.1)
18. Do not work temp views (view-14.1)
19. Smth do not clear with DROP TABLE and DROP VIEW (view-18.1)
20. Inserting in tables with names 'tbooking' and 'parent1' sometimes fails and only not in lldb.
21. Error with inserting negative numbers as numbers. But working, if inserting as blob.
22. OR optimization is not applied for 'WHERE ..=.. OR ..=..' where all columns are indexed.



