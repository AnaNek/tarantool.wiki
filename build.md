# Building

Build is performed with assistance of the GNU make utility. The current version of Tarantool automatically builds with the module silverbox.

Two options for project build are provided:

Release: `$ make _release/tarantool_silverbox`

Optimization is enabled

Debug: `$ make _debug/tarantool_silverbox`

Symbols of the source code are included in the binary file

Following environment variables are recognised:

* `CC`: compiler to use
* `DEBUG`: build with extended debugging, when `DEBUG=2` even more debugging is enabled
* `HAVE_RAGEL`: ragel is installed on build machine
* `HAVE_CONFETTI`: confetti is installed on build machine
* `HAVE_GIT`: git is installed on build machine
* `CORO_IMPL`: select libcoro backend
