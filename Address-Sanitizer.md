**[AddressSanitizer](https://en.wikipedia.org/wiki/AddressSanitizer)** or **ASan** is a tool that detects memory corruption bugs and leaks at runtime. **ASan** is a modern faster alternative to **Valgrind**. It's based on compiler instrumentation.

## Prerequisites

`clang >= 3.9` is necessary. Although **Clang** supports **ASan** since version 3.1, fiber support was first introduced only in 3.9. 

### Debian and Ubuntu 

Debian Stretch, Debian Sid Ubuntu Yakkety and Ubuntu Zesty already have [clang-3.9](http://packages.ubuntu.com/search?keywords=clang-3.9&searchon=names&suite=all&section=all) package in their main archives. To get the latest version of clang for older versions of Debian/Ubuntu distributions, please visit **[apt.llvm.org](http://apt.llvm.org/)**. It may be necessary to [enable](http://askubuntu.com/questions/787383/how-to-install-llvm-3-9) LLVM project's [repository](http://apt.llvm.org) in `apt` settings.

Install required packages:

```
sudo apt-get install clang-3.9 llvm-3.9 llvm-3.9-dev
```

To get symbol names please **create a symbolic link** to `llvm-symbolizer`. Without it, **ASan** will still work, but won't print symbol names:

```
sudo ln -s llvm-symbolizer-3.9 /usr/bin/llvm-symbolizer
```

### macOS

Please upgrade to the latest version of XCode.

[WIP]

### Usage

In order to enable ASAN during Tarantool build, pass the following options to cmake:

```
cd path/to/tarantool
make distclean
CC=clang-3.9 CXX=clang++-3.9 cmake . -DENABLE_ASAN=ON
make
```

That's it. Now in case ASan detects a memory corruption bug or leak when tarantool is running, it will spit a warning to stderr.

Numerous leaks occur during Tarantool initialization, and ASAN errors on them. Later we will explicitly mark these leaks as benign. Until suppressions are done, we suggest turning off leak checking with the following environment variable:

`ASAN_OPTIONS=detect_leaks=0`

Make sure `llvm-symbolizer` tool is present to get function names instead of raw addresses (see [prerequisites](#prerequisites)).
