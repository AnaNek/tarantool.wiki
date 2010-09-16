#Administrative interface

The server supports an administrative telnet-based interface. The `admin_port` is set in the server configuration. It is possible to connect various monitoring systems to receive statistics of memory usage, issued queries, etc.

Available commands:

* `help`: a list of available commands;
* `quit`: exit the administrative interface;
* `show info`: server version, current entry in the binary log, pid of the process and the server state (master, replica);
* `show fiber`: debugging information;
* `show configuration`: configuration parameters;
* `show slab`: memory use under the slab allocator;
* `show palloc`:  memory use under the pool allocator;
* `show stat`: statistics: rps, count;
* `save coredump`: dump a core file (only for debugging!);
* `save snapshot`: dump a snapshot;