Address Sanitiser is a modern faster alternative to Valgrind. It's based on compiler instrumentation.

In order to enable ASAN during Tarantool build, pass the following options to cmake:

 `-DENABLE_ASAN=Yes -DCMAKE_C_COMPILER=clang -DCMAKE_CXX_COMPILER=clang++`

### Getting clang

`clang 3.9` or better is necessary. It may be necessary to [enable](http://askubuntu.com/questions/787383/how-to-install-llvm-3-9) LLVM project's [repository](http://apt.llvm.org) in `apt` settings.
 
### Leaks

Numerous leaks occur during Tarantool initialisation, and ASAN errors on them. Later we will explicitly mark these leaks as benign. Until suppressions are done, we suggest turning off leak checking with the following environment variable:

`ASAN_OPTIONS=detect_leaks=0`

### Reports are showing raw addresses instead of function names

Make sure `llvm-symbolizer` tool is present.