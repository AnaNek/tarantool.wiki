Let's take a look into a bytecode, which executes uniqueness checks for table t1 with 1 primary key and 1 unique column.

```
CREATE TABLE t1(a INT PRIMARY KEY, b INT UNIQUE);
```
```
EXPLAIN INSERT INTO t1 VALUES (1, 1);
...
[10, 'MakeRecord', 2, 2, 4, '', '00', 'r[4]=mkrec(r[2..3]); for sqlite_autoindex_T1_1']
[11, 'NoConflict', 1, 13, 5, '1', '00', 'key=r[5]']
[12, 'Halt', 1555, 2, 0, 'T1.A', '02', '']
[13, 'SCopy', 3, 7, 0, '', '00', 'r[7]=r[3]; B']
[14, 'MakeRecord', 7, 1, 6, '', '00', 'r[6]=mkrec(r[7]); for sqlite_autoindex_T1_2']
[15, 'NoConflict', 2, 17, 7, '1', '00', 'key=r[7]']
[16, 'Halt', 2067, 2, 0, 'T1.B', '02', '']
[17, 'IdxInsert', 1, 4, 5, '1', '11', 'key=r[4]']
```
As we can see, UNIQUE constraints checks are done by additional lookups by SQL in index trees (OP_NoConflict + OP_Halt combinations). In this case, we can remove unnecessary checks from SQL, because the presence of the 
uniqueness in new indexes entries will be verified by Tarantool. Optimized bytecode:

```
[10, 'MakeRecord', 2, 2, 4, '', '00', 'r[4]=mkrec(r[2..3]); for sqlite_autoindex_T1_1']
[11, 'SCopy', 3, 7, 0, '', '00', 'r[7]=r[3]; B']
[12, 'MakeRecord', 7, 1, 6, '', '00', 'r[6]=mkrec(r[7]); for sqlite_autoindex_T1_2']
[13, 'IdxInsert', 1, 4, 5, '1', '11', 'key=r[4]']
```
Unnecessary lookups are removed, uniqueness in this case is verified by Tarantool only.

***

Now consider that we can have different ON CONFLICT clauses for different constraints. Available options (from SQLite documentation):

**ROLLBACK**
When an applicable constraint violation occurs, the ROLLBACK resolution algorithm aborts the current SQL statement with an SQLITE_CONSTRAINT error and rolls back the current transaction. If no transaction is active (other than the implied transaction that is created on every command) then the ROLLBACK resolution algorithm works the same as the ABORT algorithm.

**ABORT**
When an applicable constraint violation occurs, the ABORT resolution algorithm aborts the current SQL statement with an SQLITE_CONSTRAINT error and backs out any changes made by the current SQL statement; but changes caused by prior SQL statements within the same transaction are preserved and the transaction remains active. This is the default behavior and the behavior specified by the SQL standard.

**FAIL**
When an applicable constraint violation occurs, the FAIL resolution algorithm aborts the current SQL statement with an SQLITE_CONSTRAINT error. But the FAIL resolution does not back out prior changes of the SQL statement that failed nor does it end the transaction. For example, if an UPDATE statement encountered a constraint violation on the 100th row that it attempts to update, then the first 99 row changes are preserved but changes to rows 100 and beyond never occur.

**IGNORE**
When an applicable constraint violation occurs, the IGNORE resolution algorithm skips the one row that contains the constraint violation and continues processing subsequent rows of the SQL statement as if nothing went wrong. Other rows before and after the row that contained the constraint violation are inserted or updated normally. No error is returned when the IGNORE conflict resolution algorithm is used.

**REPLACE**
When a UNIQUE or PRIMARY KEY constraint violation occurs, the REPLACE algorithm deletes pre-existing rows that are causing the constraint violation prior to inserting or updating the current row and the command continues executing normally. If a NOT NULL constraint violation occurs, the REPLACE conflict resolution replaces the NULL value with the default value for that column, or if the column has no default value, then the ABORT algorithm is used. If a CHECK constraint violation occurs, the REPLACE conflict resolution algorithm always works like ABORT.

When the REPLACE conflict resolution strategy deletes rows in order to satisfy a constraint, delete triggers fire if and only if recursive triggers are enabled.

The update hook is not invoked for rows that are deleted by the REPLACE conflict resolution strategy. Nor does REPLACE increment the change counter. The exceptional behaviors defined in this paragraph might change in a future release.

***

```
CREATE TABLE t1(a INT PRIMARY KEY, b UNIQUE ON CONFLICT IGNORE, c UNIQUE ON CONFLICT FAIL);
```

Insertion in primary and each secondary indexes is done in OP_IdxInsert:
```
rc = sqlite3BtreeInsert(pC->uc.pCursor, &x,
                        (pOp->p5 & OPFLAG_APPEND)!=0,
                        ((pOp->p5 & OPFLAG_USESEEKRESULT) ? pC->seekResult : 0),
                        TARANTOOL_INDEX_INSERT);
```
In order to successfully handle multiple different ON CONFLICT options in that case, we need to obtain information from Tarantool about in which concrete secondary index error had happened, extract onConflict option from that index and do appropriate action. But now Tarantool API doesn't offer such opportunity.

It means that if user specified ON CONFLICT clauses, possibilities for UNIQUE check bytecode optimizations are blocked, ON CONFLICT's needs to be resolved by SQL.

***

Also there is an opportunity for user to do queries like
```
INSERT OR REPLACE INTO t1 VALUES ...
INSERT OR IGNORE INTO t1 VALUES ..
INSERT OR FAIL INTO t1 VALUES ..
```
The key point is that error action after OR will override any ON CONFLICT's for all constraints in table. It means that now error action for each unique index is completely determined and uniqueness check can be optimized. But there is one thing:
```
In Tarantool:
s:replace{1, 2}
s:replace{3, 2}
---
- error: Duplicate key exists in unique index 'sk' in space 'test'
```

However, SQLite documentations says, that REPLACE semantics assumes removing conflicting row and replacing it with a new one, and Tarantool doesn't follow the semantics in the example above (conflict in secondary indexes, not in primary).
There are two possible solutions in that case:
1) Change REPLACE semantics in SQL - make it similar to Tarantool.
2) Do removing and replacing conflicting rows in secondary indexes by Tarantool. Optimize INSERT OR REPLACE bytecode only if there is PK index and there are no secondary indexes.
