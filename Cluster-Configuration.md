## Proposal

Implement the common configuration for asynchronous replication, bsync and sharding:

```lua
box.cfg {
    replication = {
        peers = {
            { uri = 'localhost:33130', zone = 'moscow', replica_set='0' };
            { uri = 'localhost:33131', zone = 'ny', replica_set='0' };
            { uri = 'localhost:33132', zone = 'london', replica_set='0' };
        };
        login = "default login if not specified in peers";
        password = "";
        mode = "async|bsync";
        redundancy = "2";
        -- ... other async/bsync replication parameters:
        -- read_timeout = xx;
        -- write_timeout = xx;
     }
}
```

## TODO

* default `port`, `login` and `password`