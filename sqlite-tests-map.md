# SQLite Test Map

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



