For the three major constraints - `UNIQUE`, `FOREIGN KEY` and `CHECK` -
the order doesn't matter when they all have the same error action. However, we are having a problems when we have multiple constraints with ON CONFLICT REPLACE clause, because we need to strictly decide its execution order. And the only thing that SQLite guarantees is that REPLACE constraints will be moved to the end of check.

```
CREATE TABLE t1(a INT PRIMARY KEY, b INT UNIQUE ON CONFLICT REPLACE, c INT UNIQUE ON CONFLICT REPLACE, d INT UNIQUE);
```
```
[12, 'MakeRecord', 2, 4, 6, '', '00', 'r[6]=mkrec(r[2..5]); for sqlite_autoindex_T3_1']
[13, 'NoConflict', 1, 15, 7, '1', '00', 'key=r[7]']
[14, 'Halt', 1555, 2, 0, 'T3.A', '02', '']
[15, 'SCopy', 5, 9, 0, '', '00', 'r[9]=r[5]; D']
[16, 'MakeRecord', 9, 1, 8, '', '00', 'r[8]=mkrec(r[9]); for sqlite_autoindex_T3_4']
[17, 'NoConflict', 2, 19, 9, '1', '00', 'key=r[9]']
[18, 'Halt', 2067, 2, 0, 'T3.D', '02', '']
[19, 'SCopy', 4, 11, 0, '', '00', 'r[11]=r[4]; C']
[20, 'MakeRecord', 11, 1, 10, '', '00', 'r[10]=mkrec(r[11]); for sqlite_autoindex_T3_3']
[21, 'NoConflict', 3, 25, 11, '1', '00', 'key=r[11]']
[22, 'Column', 3, 0, 14, '', '00', 'r[14]=T3.A']
[23, 'NotFound', 1, 25, 14, '1', '00', 'key=r[14]']
[24, 'Delete', 1, 0, 0, 'T3', '00', '']
[25, 'SCopy', 3, 13, 0, '', '00', 'r[13]=r[3]; B']
[26, 'MakeRecord', 13, 1, 12, '', '00', 'r[12]=mkrec(r[13]); for sqlite_autoindex_T3_2']
[27, 'NoConflict', 4, 31, 13, '1', '00', 'key=r[13]']
[28, 'Column', 4, 0, 14, '', '00', 'r[14]=T3.A']
[29, 'NotFound', 1, 31, 14, '1', '00', 'key=r[14]']
[30, 'Delete', 1, 0, 0, 'T3', '00', '']
[31, 'IdxInsert', 1, 6, 7, '1', '11', 'key=r[6]']
```

The problem is that result of multiple constraints with ON CONFLICT REPLACE is completely unpredictable, which is not good.
The solution is:
1) Ban for user an opportunity to create multiple constraints with ON CONFLICT REPLACE
2) Change execution order:
  1. Check constraint with ON CONFLICT REPLACE before BEFORE triggers, try to find conflicting rows and replace it if found.
  2. Fire BEFORE triggers
  3. Check all constraints (including the one with ON CONFLICT REPLACE, but during that check iteration it should error if conflict happens)
  4. Fire AFTER triggers
  5. Finish insertion