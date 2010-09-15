#Admin interface

The server supports an administrative interface by telnet. The port admin_port is shown in the server configuration. It is possible to connect various monitoring systems to receive statistics of memory usage, issued queries, etc.

Available commands:

* `help`: a list of available commands
* `quit`: exit the administrative interface
* `show info`: information of the server version, current entry in the binary log, pid of the process and the server state (master, replica)
* `show fiber`: debugging information
* `show configuration`: print the configuration parameters
* `show slab`: information about memory use under the slab allocator
* `show palloc`: information about memory use under the pool allocator
* `show stat`: information of incoming queries
* `save coredump`: dump a core file (only for debugging!)
* `save snapshot`: dump a snapshot