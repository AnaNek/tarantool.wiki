# Tarantool 1.6.8

1.6.8 is a maintenance release in 1.6.x series.

Release tag is `1.6.8-524-gec0269c`

## Functionality added or changed

* Tarantool 1.6.8 fully supports ARMv7 and ARMv8 (aarch64)<sup>[*](#footnote1)</sup> processors. Now it possible to use Tarantool on the wide range of consumer devices, starting from popular Raspberry PI 2 to coin-size embedded boards and noname mini-micro-nano-PCs.
  [#1153](https://github.com/tarantool/tarantool/issues/1153)
* Comparators optimization for multi-part indexes - up 30% performance boost for some cases
  [#969](https://github.com/tarantool/tarantool/issues/969)
* Allocators optimizations - up to 15% performance boost
  [#1298](https://github.com/tarantool/tarantool/issues/1298)
* Speed up replication relay by avoiding unnecessary directory scans
  [#1150](https://github.com/tarantool/tarantool/issues/1150)
* Support for random time intervals for snapshot daemon
  [#732](https://github.com/tarantool/tarantool/issues/732)
* Sophia was upgraded to [v2.1](https://github.com/pmwkaa/sophia/releases/tag/version_2.1) (please note [incompatible changes](#sophia-incompatible) below):
  - Serializable Snapshot Isolation (SSI)
  - RAM Storage Mode
  - Anti-Cache Storage Mode
  - Persistent Caching Storage Mode
  - Implemented AMQ Filter
  - LRU Mode
  - Separate Compression for Hot and Cold data
  - Snapshot implementation for Faster Recovery
  - Upsert reorganizations and fixes
  - New Performance metrics
* Allow to remove servers with non-zero LSN from _cluster space
  [#1219](https://github.com/tarantool/tarantool/issues/1219)
* net.box now automatically reloads space and index definitions
  [#1183](https://github.com/tarantool/tarantool/issues/1183)
* The number of supported indexes per space was increased to 128
  [#1311](https://github.com/tarantool/tarantool/issues/1311)
* New native `systemd` configuration with support of multi-instance management
  and daemon supervision (CentOS 7 and Fedora 22+ only).
  Please note [Incompatible changes](#systemd-incompatible) below).
  [#1264](https://github.com/tarantool/tarantool/issues/1264)
* Tarantool package was accepted to the official [Fedora repositories]
  (https://apps.fedoraproject.org/packages/tarantool). EPEL (CentOS/RHEL) packages are coming soon.
* Tarantool brew formula (OS X) was accepted to the official Homebrew repository
  [#580](https://github.com/tarantool/tarantool/issues/580)
* Support for clang on FreeBSD
  [#786](https://github.com/tarantool/tarantool/issues/786)
* Support for musl libc which is used by Alpine Linux and Docker images.
  [#1249](https://github.com/tarantool/tarantool/issues/1249)
* Support for GCC 6.0
* Ubuntu Wily, Ubuntu Xenial, Fedora 22, Fedora 23, Fedora 24 were added to the list of supported distributions.
* box.info.cluster.uuid contains server UUID
  [#1117](https://github.com/tarantool/tarantool/issues/1117)
* `fiber.storage()` API is now documented
  [#1169](https://github.com/tarantool/tarantool/issues/1169)
* `clock` module is now documented
  [#1170](https://github.com/tarantool/tarantool/issues/1170)

<a name="footnote1">* <b>aarch64</b> qemu works well, but we don't have real hardware to check.

## Bugs fixed

* IPROTO: call returns wrong tuple
  [#291](https://github.com/tarantool/tarantool/issues/291)
* box.snapshot() aborts if the server is out of file descriptors
  [#1094](https://github.com/tarantool/tarantool/issues/1094)
* Fix replication JOIN with Sophia
  [#1239](https://github.com/tarantool/tarantool/issues/1239)
* Fix UPSERT with Sophia
  [#1162](https://github.com/tarantool/tarantool/issues/1162)
* Fix stack overflow in Sophia on FreeBSD and/or OS X
  [#1217](https://github.com/tarantool/tarantool/issues/1217)
  [#1337](https://github.com/tarantool/tarantool/issues/1337)
* Box.once should wait before the server enters RW mode
  [#1075](https://github.com/tarantool/tarantool/issues/1075)
* Crash in matras_touch() on TREE index
  [#1185](https://github.com/tarantool/tarantool/issues/1185)
* index:count() is not O(1)
  [#1323](https://github.com/tarantool/tarantool/issues/1323)
* box.tuple.new() segmentation fault on out of memory
  [#1345](https://github.com/tarantool/tarantool/issues/1345)
* Sophia segfault if key is NULL
  [#1280](https://github.com/tarantool/tarantool/issues/1280)
* tostring() is buggy for numbers
  [#1279](https://github.com/tarantool/tarantool/issues/1279)
* box.schema.user.drop('test', { if_exists = true }) doesn't work
  [#1266](https://github.com/tarantool/tarantool/issues/1266)
* Missing call to setgroups() before setuid()
  [#1263](https://github.com/tarantool/tarantool/issues/1263)
* Assertion `vclock_has(vclock, server_id)` on attempt to JOIN read-only master
  [#1230](https://github.com/tarantool/tarantool/issues/1230)
* Fix global variables in snapshot_daemon
  [#1218](https://github.com/tarantool/tarantool/issues/1218)
* Crash tarantool on load CSV
  [#1208](https://github.com/tarantool/tarantool/issues/1208)
* Release allocated memory after OutOfMemory error
  [#1145](https://github.com/tarantool/tarantool/issues/1145)
* Address family not supported by protocol if localhost in uri
  [#531](https://github.com/tarantool/tarantool/issues/531)
* Error message for display of a net.box result
  [#1177](https://github.com/tarantool/tarantool/issues/1177)
* segmentation fault with bsize
  [#1189](https://github.com/tarantool/tarantool/issues/1189)
* Permission denied on `tarantoolctl enter`
  [#1293](https://github.com/tarantool/tarantool/issues/1293)
* tarantoolctl fails to create /var/lib/tarantool/<instance> directory on Debian
  [#1246](https://github.com/tarantool/tarantool/issues/1246)
* Upgrading tarantool should not lead to a restart
  [#1119](https://github.com/tarantool/tarantool/issues/1119)
* require() failed to find libraries on Ubuntu/Debian with Multiarch
  [#1085](https://github.com/tarantool/tarantool/issues/1085)
* Improve YAML encoder and fix a crash on some binary data
  [#883](https://github.com/tarantool/tarantool/issues/883)
  [#354](https://github.com/tarantool/tarantool/issues/354)
  [#1226](https://github.com/tarantool/tarantool/issues/1226)
* Fix language normalization in box.schema.func.create
  [#1090](https://github.com/tarantool/tarantool/issues/1090)
* Fix misleading error messages
  [#1042](https://github.com/tarantool/tarantool/issues/1042)
  [#1342](https://github.com/tarantool/tarantool/issues/1342)
  [#1240](https://github.com/tarantool/tarantool/issues/1240)


A full list of fixed bugs is available at
https://github.com/tarantool/tarantool/issues?q=milestone%3A1.6.8+is%3Aclosed

## New rocks and packages

* Tarantool Project switched to a new Docker-based cloud [build infrastructure](http://github.com/tarantool/build).
  The new buildbot significantly decreased the commit-to-package time.
  Official repositories at [tarantool.org](http://tarantool.org) now contains the latest version of tarantool, 
  all rock module and connectors. 
* Repositories at [tarantool.org](http://tarantool.org) were moved to http://packagecloud.io cloud hosting (backed by Amazon AWS). Thanks packagecloud.io for the great service.
* [`memcached`](https://github.com/tarantool/memcached) - memcached protocol for Tarantool. Turns Tarantool into a persistent memcached with master-master replication.
* [`migrate`](https://github.com/bigbes/migrate) - a Tarantool rock for a migration from Tarantool 1.5 to 1.6

* [`cqueues`](https://github.com/tarantool/tarantool/issues/1097) - embeddable asynchronous networking, threading, and notification framework for Lua (contributed by community).

## Incompatible changes and possible caveats

* <a name="systemd-incompatible"></a>RPM packages for CentOS 7 / RHEL 7 and Fedora 22+ now use native systemd
  configuration without legacy sysvinit shell scripts. Systemd provides it own
  facilities for multi-instance management. To upgrade please perform the
  following steps:
   - Ensure that INSTANCENAME.lua file is present in
     `/etc/tarantool/instace.available`
   - Stop INSTANCENAME using `tarantoolctl stop INSTANCENAME`
   - Start INSTANCENAME using `systemctl start tarantool@INSTANCENAME`
   - Enable INSTANCENAME during system boot using
     `systemctl enable trantool@INTANCENAME`
   - /etc/tarantool/instance.enabled directory is now deprecated for
     systemd-enabled platforms.
  Refer to http://tarantool.org/doc/book/administration.html for additional
  information.
* <a name="sophia-incompatible"></a>Sophia was upgraded to v2.1 to fix upsert, memory corruption and other bugs.
  Sophia v2.1 doesn't support old v1.1 data format due to incompatible changes
  in Sophia upstream. Please consider to use Tarantool replication to upgrade.
  Tarantool Team managed to synchornize release cycles of
  Sophia and Tarantool. Sophia development now goes together hand in hand with
  Tarantool: 1.6.x series will receive all bugfixes.
  All features will go to 1.7.x series.
  [#1222](https://github.com/tarantool/tarantool/issues/1222)
* Ubuntu Vivid, Fedora 20, Fedora 21 were deprecated due to EOL.
* i686 packages were deprecated. Please use our RPM and DEB specs to build these on your infrastructure.
* Please update your `yum.repos.d` and/or apt `sources.list.d` according to instructions at http://tarantool.org/download.html

About Tarantool. Tarantool is a general purpose database with MsgPack/JSON
data format, ACID transactions, secondary indexes, master-master replication,
multiple storage engines (persistent in-memory and on-disk) and flexible
Lua and C/C++ stored procedures support. The development process is fully
open and source code is available under BSD license from http://tarantool.org and
https://github.com/tarantool/tarantool