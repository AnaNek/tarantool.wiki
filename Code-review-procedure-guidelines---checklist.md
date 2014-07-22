* Coding style (we use Linux Kernel style, the rest is in the  [developer manual](http://tarantool.org/tarantool_developer_guide.html)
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
***

**P.S: it might NOT be your code but it will be your neck.**