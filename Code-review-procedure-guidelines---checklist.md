* Coding style (we use Linux Kernel style, the rest is in the  [developer manual](http://tarantool.org/doc/dev_guide/index.html)). To verify coding style `indent` 
(`apt install indent`) tool might be used as following:
```
linux $ indent -nbad -bap -nbc -bbo -hnl -br -brs -c33 -cd33 -ncdb -ce \
-ci4 -cli0 -d0 -di1 -nfc1 -i8 -ip0 -l80 -lp -npcs -nprs -sai -saf \
-saw -ncs -nsc -sob -nfca -cp33 -ss -ts8 -il1 <filename>

mac $ indent -nbad -bap -nbc -br -brs -c33 -cd33 -ncdb -ce -ci4 -cli0 \
-d0 -di1 -nfc1 -i8 -ip0 -l80 -lp -npcs -nsc -sob -i8 -sc <filename>
```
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

# The most commonplace recommendations to pass out a review
1. Put the branch and issue web links after `---` in the single-commit patch, and in the cover letter in multi-commit patch. Like this:
```
Restrict the maximal packet size to 2GB.

Closes #3464
---
Branch: https://github.com/tarantool/tarantool/tree/gerold103/gh-3464-iproto-100-cpu
Issue: https://github.com/tarantool/tarantool/issues/3464
```

2. Put a new patch version at the end of the email after you have fixed all remarks.

3. Write a subsystem name before commit title. Like this: `box: add something to box API`. Not like this: `Add something to box API`.

4. Do not enclose `if`, `for`, `while`, `do while` body into `{}` when the body consists of a single line.