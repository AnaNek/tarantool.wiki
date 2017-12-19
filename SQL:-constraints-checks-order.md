In SQL we have three four major constraints - 'UNIQUE', 'FOREIGN KEY', 'CHECK' and 'NOT NULL'.

Also we have non-standard [ON CONFLICT](https://github.com/tarantool/tarantool/wiki/SQL:-ON-CONFLICT-clause-for-INSERT,-UPDATE-statements) clause, which propose what kind of action SQL should do if error happens. ON CONFLICT clause can be ABORT, FAIL, ROLLBACK, IGNORE, REPLACE. Except for REPLACE option, constraint checking order doesn't matter, because ABORT, FAIL, ROLLBACK, IGNORE semantics doesn't affect space data. According to that, constraint checking order in INSERT/UPDATE statements:

1. Check all NOT NULL constraints with ON CONFLICT REPLACE option. If user didn't specify DEFAULT value for that column, change error action to ABORT and check new value. If user specified DEFAULT value and conflict happened, replace conflicting value with a DEFAULT one.
2. Check all UNIQUE constraints with ON CONFLICT REPLACE clause. If there is a conflicting row, replace it with a new one.
3. Fire all BEFORE triggers.
4. Check all NOT NULL constraints. If there was a REPLACE error action for a particular column, change it to ABORT and check new values.
5. Check all CHECK constraints.
6. Check all UNIQUE constraints. During that iteration error action is ABORT for all constraints with ON CONFLICT REPLACE. All conflicting rows replacing happened on step 2, on that step we don't change anything in space.
7. Fire all AFTER triggers.
8. Prepare new tuples and finish insertion/update by calling Tarantool API.