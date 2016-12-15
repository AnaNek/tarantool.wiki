* Coding style (we use Linux Kernel style, the rest is in the  [developer manual](http://tarantool.org/doc/dev_guide/index.html));
* Specification (if there is none - have one created);
* Task-specific tests:
   * patches for bugs should include a test case or explain in commit comments why it's not present
   * code coverage;
   * tests are NOT too slow or time-consuming;  
   * test results are meeting performance/behavior expectations (as per spec);

* Code readability: concise, readable and reasonably commented;
* Memory issues: leaks, access faults  (valgrind-enabled tests must pass);
* Any other reasons to revise/correct the code before it goes to production (main);
* Whenever you review/approve a bug, more or less formalized comment should be written at http://github.com/tarantool/tarantool/issues.

**P.S: it might NOT be your code but it will be your neck.**

More details:
* In C check, that `diag_set`'s are set in all memory error places;
* Check grammar in code comments;
* All temporary objects must be freed;
* Remove unused variables;
* Maximal length of comment lines - 66 symbols;
* Maximal length of code lines - 80 symbols;
* All functions must have comments in doxygen style, it is need to specify all possible `@param` and `@retval`;
* Use `const` for parameters, if possible;
* Remove trailing spaces;
* Need to check `NULL` return value from functions, that returns pointer.
* Function must accept same parameters that were specified in the function comment `@param` tags;