## Proposal

Implement the common configuration and monitoring for asynchronous replication,
synchronous replication (bsync) and sharding.

## Configuration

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

Available keys for `peer`:

* `uri` - remote URI (login:password@host:port)
* `zone` - sharding zone
* `replica\_set` - replication set

## Monitoring

```yaml
> box.info.replication
---
- host_1:
    peer:
      host: <host>
      family: <family>
      port: <port>
    status: connected
    idle: <idle>
    vclock: {1: 4}
    type: upstream
```

## TODO

* default `port`, `login` and `password` options in cfg
* how to get peer name for connected replicas
