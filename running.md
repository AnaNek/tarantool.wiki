#Running

**Storage initialization is *required* (--init_storage) before first run**

## As single server

It is sufficient to use the configuration file with default values

## Local Hot Standby

Two or more servers are used simultaneously, so that one is the master and the others service only readonly queries.<br>
All daemons must be deployed on only one host.<br>
The primary port must be the same in all configuration files<br>
admin and secondary ports must be different<br>
Configuration of tables and indexes must be identical.<br>
The path of the binary logs and snapshots must be identical<br>

## Network Hot Stanby

It is required to configure at least 3 daemons<br>

The main daemon is on host 1<br>

The transmission server is on host 1. <br>
This server is deployed with the --feeder parameter. <br>
snap_dir and wal_dir must agree with the configuration of the main daemon.<br>
 
Remote replica (host 2)<br>
It is required to include remote_hot_standby and indicate the IP and port on which the transmission server will be listening.
