[Version 1.5.2](https://github.com/tarantool/tarantool/issues?milestone=3&state=closed)
-------------
(bugfix release, released 2013-12-06)

### Incompatible changes

- TEE option in the command line client (``tarantool``) is replaced with 
  analogous PAGER option ([gh-121](http://github.com/tarantool/tarantool/issues/121))

### New and obsolete platforms

Ubuntu  "Quantal", "Raring" and "Saucy" were added.
Debian "Squeeze" is no longer supported.

### Functionality added or changed

- instead of using a pure copy-on-write and fork for 
  snapshot, Tarantool began using tuple versions when saving a
  snapshot. During snapshot, the slab allocator is put into
  "delayed free" mode, in which old tupels are not removed, so
  that they can be put to the snapshot. Once a snapshot is done,
  these tuples are garbage collected. This significantly improved
  speed of fork() for ``save snapshot`` and reduced snapshot
  process memory consumption (odnoklassniki,
  [@yuran](http://github.com/yuran)).

- the previous feature unraveled a [bug in OpenVZ]()
  which caused Tarantool to crash with segmentation violation
  under OpenVZ. While the bug in OpenVZ is being fixed, a
  patch which automatically detects OpenVZ and disables
  tuple versioning on it was implemented
  ([gh-91](http://github.com/tarantol/tarantoool/issues/91), 
  [@unera](http://github.com/unera))

- replica process title as well as 'show info' 'status'
  field now reflects the state of the replica. When a replica
  has just started, the field contains "connecting", 
  once connected, the field say "connected", and if connection
  has failed and the replica is trying to reconnect, the field
  contains "failed" (mail.ru, @rtsisyk)

- A new statement on the administrative console 'show index'
  displays memory used by Tarantool indexes (odnoklassniki
  contribution @yuran)

- 'show slab' now displays the amount of memory wasted by 
   the slab allocator due to internal fragmentation
   (odnoklassniki, @yuran)

- when saving a snapshot, and snap_io_rate_limit is set, the server now
  fsync()s the snapshot file once in every snap_io_rate_limit
  bytes. This reduces potentially destructive impact of the
  file system cache and its parameters on the disk utilization
  snap_io_rate_limit is supposed to limit.

- box.session storage, there is now a Lua table in every
  connection which is automatically cleaned up by the server
  when the connection is destroyed. (gh-26, @unera)

- Numerous additions and improvements in the User Guide
   . new Tarantool tutorial
   . description of the binary format of the write ahead log
   . tarantar, tarancheck, tarantool, tarantool_deploy utilities
   . basic examples for a few programming languages,
     PHP, Perl, Python, C
   . documentation for Tarantool plugins, in particular
     MySQL and PostgreSQL connector plugin
   . a Lua tutorial 
   . numerous corrections and improvements throughout the manual
   . added a new manual Appendix with server limitations
   (ocelot.ca @pgulutzan)

- tarantool command line client now only requires one of
   the ports (either binary -p or administrative -a) and discovers the
   remaining ports automatically using the specified port (gh-90 
   mail.ru,
   @bigbes92)

- tarantool command line client now supports pager option.
   For example, you can set pager to 'grep' to filter server 
   output. (gh-59, @bigbes92)

 * tarantar now supports log_dir/snap_dir in the configuration file

 

- opentar-64, update_op_delete (multi-delete in 1.6)


     opentar53: review fixes

    opentar53-sigterm: remove pid file on SIGTERM during the boot process

	     Set signal handler for all signals, not just SIGTERM.
		     Print signal name to the log on exit.




### Build

- numerous build fixes on CentOS, ArchLinux, FreeBSD
- gh-113
- gh-110
- gh-80
- gh-89

### Bugs fixed (server)
 Server:
- gh-62
- gh-43
- gh-56
- gh-53
- gh-38
- gh-35
- opentar-48
- opentar-52
- gh-47
- remote cookie is now saved in wal
- gh-44
- gh-37
- gh-33
- opentar-43
- memory leak in box.ipc.channel Unera
- opentar-42
- gh-112 - sigsergv during reload configuration
- gh-65
- gh-72 print() in a background fiber could hog memory
   (@rtsisyk)
- gh-103
 gh-54
- gh-94
- gh-76
- gh-87


- gh-91, gh-118 - OpenVZ
- gh-68
- luajit update to 2.0.2
- gh-119 A dead fiber could get reused prematurely (@kostja)
 gh-131 A hang in box.fiber.resume() if an attached fiber is cancelled
 (@kostja)
 * gh-99 salloc initialization is not checked at startup, @rtsisyk
 * gh-100 Segmentation fault if rows_per_wal =  1 (@rtsisyk)
 Tools:
 * gh-104
 * gh-121
 * gh-122
 * gh-123 box.index.count and box.index.iterator do not check arguments
   (@rtsisyk)

 * gh-93 tarantar segfault due to uninitialized variable access, @pmwkaa
 * gh-59
 * gh-102
 * gh-107 box.tuple.unpack asserts on extra arguments

- tarantar-limit and tarantar-daemon 
  tarantar-lsn
  * better snapshot player
  * space filter for snapshot files
  * pretty print backtrace, demangle names
  * ignore sigusr1/sigusr2 in spawner/replication process
  * io is part of sandbox


      lua-recvfrom: bugfix 1209189
	      Using box.socket:recvfrom on udp socket causing 100% CPU
		      utilization instead of idle
			      https://bugs.launchpad.net/tarantool/+bug/1209189


    Fix for bug #1204040: cdata, that returns, may be not only UINT64 or
	INT64


  * new rpm spec installs tarantool to /usr/bin


