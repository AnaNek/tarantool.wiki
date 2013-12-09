[Version 1.5.2](https://github.com/tarantool/tarantool/issues?milestone=3&state=closed)
-------------
(bugfix release, released 2013-12-06)

### Incompatible changes

- TEE option in the command line client (``tarantool``) is replaced with 
  analogous PAGER option
  ([gh-59](http://github.com/tarantool/tarantool/issues/59),
  [@bigbes92](http://github.com/bigbes92))

### New and obsolete platforms

Ubuntu  "Quantal", "Raring" and "Saucy" were added.
Debian "Squeeze" is no longer supported.
There is now a spec for building Tarantool "DMG"
packages on Mac OS X.
SuSE 13.1 is support fixed.

### Functionality added or changed

- instead of using a pure copy-on-write and ``fork()`` for 
  snapshot, Tarantool began using *tuple versions* when saving a
  snapshot. During snapshot, the slab allocator is put into
  "delayed free" mode, in which old tupels are not removed, so
  that they can be put to the snapshot. Once a snapshot is done,
  these tuples are garbage collected. This significantly improved
  speed of ``fork()`` for ``save snapshot`` and reduced snapshot
  process memory consumption (patch by odnoklassniki,
  [@nevinitsin](http://github.com/nevinitsin)).

- the previous feature unraveled a [bug in OpenVZ](http://bugzilla.openvz.org/show_bug.cgi?id=2805)
  which caused Tarantool to crash with segmentation violation
  under OpenVZ. While the bug in OpenVZ is being fixed, a
  patch which automatically detects OpenVZ and disables
  tuple versioning on it was implemented
  ([gh-91](http://github.com/tarantol/tarantoool/issues/91), 
  [@unera](http://github.com/unera))

- replica process title and 'show info' 
  now reflects the state of a replica. When the replica
  has just started, the field contains ``connecting``, 
  once connected, the field says ``connected``, and if connection
  has failed and the replica is trying to reconnect, the field
  contains "failed" ([@rtsisyk](http://github.com/rtsisyk))

- a new statement on the administrative console 'show index'
  displays memory used by Tarantool indexes (odnoklassniki
  contribution [@nevinitsin](http://github.com/nevinitsin))

- 'show slab' now displays the amount of memory wasted by 
  the slab allocator due to internal fragmentation
  (odnoklassniki contribution, [@nevinitsin](http://github.com/nevinitsin))

- when saving a snapshot, with ``snap_io_rate_limit`` set, the server
  now ``fsync()``s the snapshot file once in every ``snap_io_rate_limit``
  bytes. This reduces potentially destructive impact of the file system
  cache and its parameters on the disk utilization, i.e. actually does the
  job ``snap_io_rate_limit`` was designed to do (odnoklassniki contribution,
  [@nevinitsin](http://github.com/nevinitsin))

- there is now a local Lua table ``box.session.storage`` in every
  connection which is automatically cleaned up by the server when the
  connection is destroyed.
  ([gh-26](http://github.com/tarantool/tarantoo/issues/26,
  [@unera](http://github.com/unera)

- a new UPDATE operation ``multi-delete`` can delete multiple
  fields ([@rtsisyk](http://github.com/rtsisyk) )

- when reading the snapshot, the server now responds to signals
  and can be terminated ([@rtsisyk](http://github.com/rtsisyk)

- replication spanwer process now ignores SIGUSR1/SIGUSR2 signals,
  since these signals are used to save a snapshot and should not
  kill any applicaiton in tarantool server process group
  ([@kostja](http://github.com/kostja))

- Tarantool now tries to give the ``logger`` option in the configuration
  file a basic check at start, and refuse to start if it turns out to be
  broken.  Otherwise, if logger option was set incorrectly, the server
  could not even complain about it anywhere, since it had no logs.
  ([@kostja](http://github.com/kostja))

- Lua ``io`` and ``package`` libraries were added to the
  list of libraries disabled in sandbox mode.

- numerous additions and improvements in the User Guide
  * new Tarantool tutorial
  * description of the binary format of the write ahead log
  * tarantar, tarancheck, tarantool, tarantool_deploy utilities
  * basic examples for a few programming languages,
    PHP, Perl, Python, C
  * documentation for Tarantool plugins, in particular
    MySQL and PostgreSQL connector plugin
  * a Lua tutorial 
  * numerous corrections and improvements throughout the manual
  * added a new manual Appendix with server limitations
    (ocelot.ca [@pgulutzan](http://github.com/ocelot-inc))

- ``tarantool`` command line client now only requires one of
  the ports (either binary -p or administrative -a) and discovers the
  remaining ports automatically using the specified port
  ([gh-90](http://github.com/tarantool/tarantool/issues/90),
  [@bigbes92](http://github.com/bigbes92))

- ``tarantool`` command line client now supports PAGER option.
  For example, you can set pager to 'grep' to filter server 
  output. ([gh-59](http://github.com/tarantool/issues/59),
  [@bigbes92](http://github.com/bigbes92))

- ``tarantar`` now supports ``log_dir``/``snap_dir``
  options in the configuration file
  [@bigbes92](http://github.com/bigbes92)

- ``tarantar`` now can be given a memory limit, work in daemon mode, and
  create a snapshot up to the given LSN.
  [@pmwkaa](http://github.com/pmwkaa)

- ``tarantool`` printer for snapshots and xlogs was prettified, 
  added filtering support for lsns when playing snapshot files
  [@bigbes92](http://github.com/bigbes92)


### Bugs fixed (server)
- [gh-33](http://github.com/tarantool/tarantool/issues/33)
- [gh-35](http://github.com/tarantool/tarantool/issues/35)
- [gh-37](http://github.com/tarantool/tarantool/issues/37)
- [gh-38](http://github.com/tarantool/tarantool/issues/38)
- [gh-43](http://github.com/tarantool/tarantool/issues/43)
- [gh-44](http://github.com/tarantool/tarantool/issues/44)
- [gh-47](http://github.com/tarantool/tarantool/issues/47)
- [gh-53](http://github.com/tarantool/tarantool/issues/53)
- [gh-54](http://github.com/tarantool/tarantool/issues/54)
- [gh-56](http://github.com/tarantool/tarantool/issues/56)
- [gh-62](http://github.com/tarantool/tarantool/issues/62)
- [gh-65](http://github.com/tarantool/tarantool/issues/65)
- [gh-68](http://github.com/tarantool/tarantool/issues/68)
- [gh-72](http://github.com/tarantool/tarantool/issues/72) 
  print() in a background fiber could hog memory
- [gh-76](http://github.com/tarantool/tarantool/issues/76)
- [gh-87](http://github.com/tarantool/tarantool/issues/87)
- [gh-91],(http://github.com/tarantool/tarantool/issues/91)
- [gh-94](http://github.com/tarantool/tarantool/issues/94)
- [gh-99] (http://github.com/tarantool/tarantool/issues/99)
  salloc initialization is not checked at startup, @rtsisyk
- [gh-100](http://github.com/tarantool/tarantool/issues/100)
  Segmentation fault if rows_per_wal =  1 (@rtsisyk)
- [gh-103](http://github.com/tarantool/tarantool/issues/103)
- [gh-107](http://github.com/tarantool/tarantool/issues/107)
  box.tuple.unpack asserts on extra arguments
- [gh-112](http://github.com/tarantool/tarantool/issues/112)
  SIGSEGV during reload configuration (@rtsisyk)
- [gh-118](http://github.com/tarantool/tarantool/issues/118)
  OpenVZ
- [gh-119](http://github.com/tarantool/tarantool/issues/119)
  A dead fiber could get reused prematurely (@kostja)
- [gh-123](http://github.com/tarantool/tarantool/issues/123)
  box.index.count and box.index.iterator do not check arguments
   (@rtsisyk)
- [gh-131](http://github.com/tarantool/tarantool/issues/131)
  A hang in box.fiber.resume() if an attached fiber is cancelled
 (@kostja)
- [lp-1209189](https://bugs.launchpad.net/tarantool/+bug/1209189)
  Using box.socket:recvfrom on udp socket causing 100% CPU
  utilization instead of idle
- [lp-1204040](https://bugs.launchpad.net/tarantool/+bug/1204040)
  Fix for bug #1204040: cdata, that returns, may be not only UINT64 or
  INT64
- memory leak in box.ipc.channel 
  ([@unera]

### Bugs fixed (tools)
- opentar-42(http://github.com/tarantool/tarantool/issues/)
- opentar-43(http://github.com/tarantool/tarantool/issues/)
- opentar-52(http://github.com/tarantool/tarantool/issues/)
- opentar-48(http://github.com/tarantool/tarantool/issues/)
- remote cookie is now saved in wal (@alyapunov)

- [gh-93](http://github.com/tarantool/tarantool/issues/93)
  tarantar segfault due to uninitialized variable access
  @pmwkaa
- [gh-102](http://github.com/tarantool/tarantool/issues/102)
- [gh-104](http://github.com/tarantool/tarantool/issues/104)
- [gh-121](http://github.com/tarantool/tarantool/issues/121)
- [gh-122](http://github.com/tarantool/tarantool/issues/122)
