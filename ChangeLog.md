# What is Tarantool.

Tarantool is an in-memory database and application server.
It's compatible with Lua 5.1 so you can use plain Lua rocks as
Tarantool packages. It has fiber execution model, which
allows you to extend the database with custom application
logic. It provides a number of own packages (see
http://rocks.tarantool.org) based on Tarantool plugin API.

# Tarantool 1.6.8

Date released: 2016-02-25

1.6.8 is a maintenance release in 1.6.x series.

Release tag is `1.6.8-524-g3fa321f`

## Functionality added or changed

* Tarantool 1.6.8 fully supports ARMv7 and ARMv8 (aarch64)<sup>[*](#footnote1)</sup> processors. Now it is possible to use Tarantool on a wide range of consumer devices, starting from popular Raspberry PI 2 to coin-size embedded boards and no-name mini-micro-nano-PCs, [#1153](https://github.com/tarantool/tarantool/issues/1153).
* Tuple comparator functions were optimized, providing up to 30% performance boost when an index key consists of 2, 3 or more parts, [#969](https://github.com/tarantool/tarantool/issues/969).
* Tuple allocator changes give another 15% performance improvement, [#1298](https://github.com/tarantool/tarantool/issues/1298).
* Replication relay performance was improved by reducing the amount of data directory re-scans, [#1150](https://github.com/tarantool/tarantool/issues/1150).
* A random delay was introduced into snapshot daemon, reducing the chance that multiple instances take a snapshot at the same time, [#732](https://github.com/tarantool/tarantool/issues/732).
* Sophia storage engine was upgraded to [v2.1](https://github.com/pmwkaa/sophia/releases/tag/version_2.1) (please note [incompatible changes](#sophia-incompatible) below):
  - serializable Snapshot Isolation (SSI),
  - RAM storage mode,
  - anti-cache storage mode,
  - persistent caching storage mode,
  - implemented AMQ Filter,
  - LRU mode,
  - separate compression for hot and cold data,
  - snapshot implementation for Faster Recovery,
  - upsert reorganizations and fixes,
  - new performance metrics.
* [#1219](https://github.com/tarantool/tarantool/issues/1219)
  Allow to remove servers with non-zero LSN from _cluster space.
* [#1183](https://github.com/tarantool/tarantool/issues/1183)
   net.box now automatically reloads space and index definitions.
* [#1311](https://github.com/tarantool/tarantool/issues/1311)
  The maximal number of indexes in space was increased to 128.
* [#1264](https://github.com/tarantool/tarantool/issues/1264)
  New native `systemd` configuration with support of instance management
  and daemon supervision (CentOS 7 and Fedora 22+ only).
  Please note [Incompatible changes](#systemd-incompatible) below).
* Tarantool package was accepted to the official [Fedora repositories]
  (https://apps.fedoraproject.org/packages/tarantool).
* Tarantool brew formula (OS X) was accepted to the official [Homebrew repository](http://brewformulas.org/tarantool)
* Clang compiler support was added on FreeBSD,
  [#786](https://github.com/tarantool/tarantool/issues/786).
* Support for musl libc, used by Alpine Linux and Docker images, was added,
  [#1249](https://github.com/tarantool/tarantool/issues/1249).
* Added support for GCC 6.0.
* Ubuntu Wily, Xenial and Fedora 22, 23 and 24 are now supported distributions for which we build official packages.
* box.info.cluster.uuid can be used to retrieve cluster UUID,
  [#1117](https://github.com/tarantool/tarantool/issues/1117).

<a name="footnote1">* <b>aarch64</b> qemu works well, but we don't have real hardware to check.

## Bugs fixed

* IPROTO: call returns wrong tuple
  [#291](https://github.com/tarantool/tarantool/issues/291),
* box.snapshot() aborts if the server is out of file descriptors
  [#1094](https://github.com/tarantool/tarantool/issues/1094),
* fix replication JOIN with Sophia
  [#1239](https://github.com/tarantool/tarantool/issues/1239),
* fix UPSERT with Sophia
  [#1162](https://github.com/tarantool/tarantool/issues/1162),
* fix stack overflow in Sophia on FreeBSD and/or OS X
  [#1217](https://github.com/tarantool/tarantool/issues/1217)
  [#1337](https://github.com/tarantool/tarantool/issues/1337),
* box.once() should wait before the server enters RW mode
  [#1075](https://github.com/tarantool/tarantool/issues/1075),
* crash in matras_touch() on TREE index
  [#1185](https://github.com/tarantool/tarantool/issues/1185),
* index:count() is not O(1)
  [#1323](https://github.com/tarantool/tarantool/issues/1323),
* box.tuple.new() segmentation fault on out of memory
  [#1345](https://github.com/tarantool/tarantool/issues/1345),
* Sophia segfault if key is NULL
  [#1280](https://github.com/tarantool/tarantool/issues/1280),
* tostring() is buggy for numbers
  [#1279](https://github.com/tarantool/tarantool/issues/1279),
* box.schema.user.drop('test', { if_exists = true }) doesn't work
  [#1266](https://github.com/tarantool/tarantool/issues/1266),
* Missing call to setgroups() before setuid()
  [#1263](https://github.com/tarantool/tarantool/issues/1263),
* Assertion `vclock_has(vclock, server_id)` on attempt to JOIN read-only master
  [#1230](https://github.com/tarantool/tarantool/issues/1230),
* Fix global variables in snapshot_daemon
  [#1218](https://github.com/tarantool/tarantool/issues/1218),
* Crash tarantool on load CSV
  [#1208](https://github.com/tarantool/tarantool/issues/1208),
* Release allocated memory after OutOfMemory error
  [#1145](https://github.com/tarantool/tarantool/issues/1145),
* Address family not supported by protocol if localhost in uri
  [#531](https://github.com/tarantool/tarantool/issues/531),
* Error message for display of a net.box result
  [#1177](https://github.com/tarantool/tarantool/issues/1177),
* segmentation fault with bsize
  [#1189](https://github.com/tarantool/tarantool/issues/1189),
* Permission denied on `tarantoolctl enter`
  [#1293](https://github.com/tarantool/tarantool/issues/1293),
* tarantoolctl fails to create /var/lib/tarantool/<instance> directory on Debian
  [#1246](https://github.com/tarantool/tarantool/issues/1246),
* Upgrading tarantool should not lead to a restart
  [#1119](https://github.com/tarantool/tarantool/issues/1119),
* require() failed to find libraries on Ubuntu/Debian with Multiarch
  [#1085](https://github.com/tarantool/tarantool/issues/1085),
* Improve YAML encoder and fix a crash on some binary data
  [#883](https://github.com/tarantool/tarantool/issues/883)
  [#354](https://github.com/tarantool/tarantool/issues/354)
  [#1226](https://github.com/tarantool/tarantool/issues/1226),
* Fix language normalization in box.schema.func.create
  [#1090](https://github.com/tarantool/tarantool/issues/1090),
* Fix misleading error messages
  [#1042](https://github.com/tarantool/tarantool/issues/1042)
  [#1342](https://github.com/tarantool/tarantool/issues/1342)
  [#1240](https://github.com/tarantool/tarantool/issues/1240),


A full list of fixed bugs is available at
https://github.com/tarantool/tarantool/issues?q=milestone%3A1.6.8+is%3Aclosed

## New rocks and packages

* Tarantool switched to a new Docker-based cloud [build infrastructure](http://github.com/tarantool/build).
  The new buildbot significantly decreases commit-to-package time.
  The official repositories at [tarantool.org](http://tarantool.org) now
  contain the latest version of the server, rocks and connectors. 
* The repositories at [tarantool.org](http://tarantool.org) were moved to
* http://packagecloud.io cloud hosting (backed by Amazon AWS). Thanks to packagecloud.io for their support of open source!
* [`memcached`](https://github.com/tarantool/memcached) - memcached text and
  binary protocol implementation for Tarantool. Turns Tarantool into a persistent memcached with master-master replication.
* [`migrate`](https://github.com/bigbes/migrate) - a Tarantool rock for migration from Tarantool 1.5 to 1.6
* [`cqueues`](https://github.com/tarantool/tarantool/issues/1097) -
* embeddable asynchronous networking, threading, and notification framework
* for Lua (thanks to contributed by community).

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

# Tarantool 1.6.7

Date released: 2016-02-25

Status of the release: This is a maintenance release in 1.6 series.

## Incompatible changes

* the syntax of 'upsert' command has been changed
  and an extra "key" argument was removed from it.  The primary
  key for look up is now always taken from the tuple, which is the
  second argument of upsert.  "upsert()" was added fairly late at
  a release cycle and the design had an obvious bug which we had
  to fix. Sorry for this.

* fiber.channel.broadcast() was removed since it wasn't used by
  anyone and didn't work properly.

* tarantoolctl "reload" command renamed to "eval"

## Functionality added or changed

* logger option now accepts a syntax for syslog output. Use uri-style
  syntax for file, pipe or syslog log destination
* replication_source now accepts an array of URIs,
  so each replica can have up to 30 peers
* RTREE index now accept two type of "distance" functions:
  "euclid" and "manhattan"
* fio.abspath() - a new function in 'fio' rock to convert
  a relative path to absolute
* the process title now can be set with an on-board "title" rock
* this release uses LuaJIT 2.1

## New rocks
* "memcached" rock; Use "memcached" rock to make
  Tarantool understand Memcached binary protocol. Text
  protocol support is in progress and will be added to the rock
  itself, without changes to the server core.

## Bugs fixed
A full list of fixed bugs is available at
https://github.com/tarantool/tarantool/issues?q=milestone%3A1.6.7+is%3Aclosed



