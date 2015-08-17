## Proposal

Implement the common configuration for asynchronous replication, bsync and sharding:

```lua
box.cfg {
    replication = {
        peers = {
            server_1 = { uri = '192.168.0.1', zone = 'mow', replica_set = 0 };
            server_2 = { uri = '192.168.8.1', zone = 'ny', replica_set=1 };
            server_3 = { uri = '192.168.16.1', zone = 'lon', replica_set=2 };
            server_4 = '192.168.24.1';
        };
        login = "default login if not specified in peers";
        password = "";
        port = 3313;
        mode = "async|bsync";
        redundancy = "2";
        -- ... other async/bsync replication parameters:
        -- read_timeout = xx;
        -- write_timeout = xx;
     }
}
```

![Cluster Configuration](images/Cluster Configuration.png)

## TODO

* default `port`, `login` and `password`
