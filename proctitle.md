#Process naming conventions:

`tarantool: [<module name>:]<process role>[@<custom_status>] [<misc info>*]`

##Possible modules/roles:

 * `box` : silverbox, key-value storage
      * `primary`: Business logic in the server is from the indicated module
      * `hot_standby/10.3.1.192:30000` : network replica. Data is received  from `10.3.1.192:30000`
      * `hot_standby/local`: local replica
 * `feeder`: network replication support
      * `acceptor`: server dispatcher transmitting data by the network
      * `client_handler 10.0.3.2:59805`: data handler by the network of the indicated client
  * `wal_writer`: The process implementing disk access and data exchange

###Note: for silverbox module following misc info is present:
 
 * `pri`: Base port available for read-write operations
  * `sec`: Port for selects
  * `adm`: Administrative interface

##Examples:

* `tarantool: box:primary pri:50000 sec:50001 adm:50002`
* `tarantool: box:primary@infobox pri:15013 sec:15523 adm:10012`
* `tarantool: box:hot_standby/local@infobox pri:15013 sec:15533 adm:10013`
* `tarantool: wal_writer`