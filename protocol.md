# Supported protocols

Tarantool comes with two protocol implementations, Memcached protocol and a custom binary protocol 
initially developed at mail.ru. In the binary protocol mode, Tarantool aslo opens an additional
port for administrative statements, such as "show info" or "save snapshot".
Please use --help switch to find out the port numbers specific to your build.

## Memcached

Given memcached=1 in the configuration file the behavior of '**tarantool_silverbox**' is similiar to that of the memcached. Command processing occurs on the primary_port, as indicated in the configuration file

* [[Information about the protocol on the developer’s site|http://code.sixapart.com/svn/memcached/trunk/server/doc/protocol.txt]]
* [[Information about the protocol from code.google.com|http://code.google.com/p/memcached/wiki/NewCommands]]

## IPROTO

* [[IPROTO/SILVERBOX protocol description|IPROTO.BNF]]