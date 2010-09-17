#Configuration

Most of the configuration parameters have default values. It is generally sufficient to make only basic configurations, such as listening port and paths for data and log storage. Configuration of the server is divided into 2 parts, configuration of the core and parameters for the modules. The example configuration file `tarantool/cfg/tarantool_cfg.cfg` with default values is included with sources.

##Configuration options

* Core configuration:
  * `username`: name of the user under whom the server operates;
  * `coredump`: flag for whether or not it is necessary to store core in case of abort or assert;
  * `admin_port`: port for administration of the server by telnet;
  * `log_level`: supported logging levels are 0 to 6;
  * configuration of memory allocation:
    * `slab_alloc_arena`: maximal size of memory (in GB), which may be utilized by user data. Usually this is determined as 10% of free memory;
    * `slab_alloc_minimal`:
    * `slab_alloc_factor`:
  * `work_dir`: working directory of the server;
  * `pid_file`: the file in which PID of the process will be saved;
  * `logger`: commands for processing logs;
     Example: `/usr/local/bin/cronolog -S /var/tarantool_box/logs/tarantool.log /var/tarantool_box/logs/tarantool.%Y.%m.%d-%H.log`;
  * `logger_nonblock`: a non-blocking log output;
     Theoretically the use of this could result in the loss of a few log entries under heavy loads, but the main process never blocks on log output.
  * `io_collect_interval`: the time interval between iterations of the base cycle. In some cases this will improve performance when many small queries are   being serviced;
* Configuration of feeder mode:
  * `wal_feeder_bind_ipaddr`:
  * `wal_feeder_bind_port`:
  * `wal_feeder_dir`:

* Silverbox parameters:
  * `snap_dir`: the directory in which snapshots will be stored. Within the system framework, the snapshot includes all user data in server memory, for a fixed time period;
  * `wal_dir`: the directory in which binary logs will be stored;
  * `primary_port`: the port to be used for all supported commands;
  * `secondary_port`: the port which will be available only for read queries, without the capability to modify data on the server;
  * `too_long_threshold`: time delta in seconds, after which a query is considered to be timed-out;
  * `rows_per_wal`: the maximal number of entries in one binary log;
  * `memcached`: if non zero primary_port is used for queries in memcached protocol;
  * `memcached_namespace`: the number of tables in which memcached data still be stored, not to exceed 255;
  * `memcached_expire_per_loop`: the maximal number of elements that may be expired in one pass;
  * `memcached_expire_full_sweep`: the time of data expiration;
  * `wal_fsync_delay`:
  * `snap_io_rate_limit`:
  * `wal_writer_inbox_size`:

  * Local replica mode:
    * `local_hot_standby`: turns on local replica mode;
    * `wal_dir_rescan_delay`:
  * Remote replica mode:
    * `remote_hot_standby`: turns on remote replica mode;
    * `wal_feeder_ipaddr`:
    * `wal_feeder_port`:

  * configuration of namespaces:
  * `<n_num>`: the number of the namespace for which configuration is made;
  * `<index_num>`: the index number in the namespace. Up to 255 indexes may be used in one namespace;
  * First formatting possibility:
    * `namespace[<n_num>].enabled`: turns on the namespace number <n_num>;
    * `namespace[<n_num>].index[<index_num>].type`: creates the type of index <index_num> in the namespace <n_num>. Type may be one of
      * `STR` a sequence of bytes
      * `NUM`: a number
    * `namespace[<n_num>].index[<index_num>].key_position`: The field number for which the index applies;
  * Second formatting possibility:<pre>
namespace = [
   {
       enabled = 0
       cardinality = -1
       estimated_rows = 0
       index = [
           {
               type = "NUM"
               key_position = -1
           }
       ]
   }
]
 </pre>