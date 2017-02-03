[AddressSanitizer](https://en.wikipedia.org/wiki/AddressSanitizer) or ASan is a tool that detects memory corruption bugs and leaks at runtime. ASan is way faster than valgrind, but it must be enabled at compile time. To build tarantool with ASan, follow the steps below.

1. Install clang >= 3.9. Although clang supports ASan since version 3.1, fiber support was first introduced only in 3.9. To get the latest version of clang for Debian/Ubuntu distributions, visit [apt.llvm.org](http://apt.llvm.org/).

2. Create a symbolic link to llvm-symbolizer. Without it, ASan will still work, but won't print symbol names.
    ```
    $ sudo ln -s llvm-symbolizer-3.9 /usr/bin/llvm-symbolizer
    ```

3. Enable clang and ASan in CMake.
    ```
    $ cd path/to/tarantool
    $ make distclean
    $ CC=clang-3.9 CXX=clang++-3.9 cmake . -DENABLE_ASAN=ON
    $ make
    ```

4. That's it. Now in case ASan detects a memory corruption bug or leak when tarantool is running, it will spit a warning to stderr.