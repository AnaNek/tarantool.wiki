#Command line parameters
* -c, --config=filename: Path of the configuration file
* -C, --cat=filename: printing of a binary log or snapshot as text
* -f, --feeder: deploying of the server in replication-by-network mode.
* -V, --version: hash of the source code revision in git
* -p, --create_pid: creating a pid file
* -v, --verbose: increase in the amount of information recorded in the logs
* -D, --daemonize: deploying of the server as a daemon

###Examples

* `$ _debug/tarantool_silverbox --config my_tarantool.cfg --init_storage`: initialize the storage at the first deployment
* `$ _debug/tarantool_silverbox --config my_tarantool.cfg --verbose`: deploy the server
* `$ _debug/tarantool_silverbox --cat=00000000000391440000.xlog`: output the data from the binary log as text