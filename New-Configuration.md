## Configuration file example

appconfig.lua:

```
box.cfg {
   app { -- application-server specific settings
        username = name;
        workdir = dir;
        pid_file = pid_file;
        logger = logger;
        log_level = ...;
        logger_nonblock = true;
        coredump = true/false;
        custom_proc_title = ?;
    },

    box = { -- database settings
        cluster = {
            remote = {
                'tcp://10.10.10.1:3301',
                'tcp://10.10.10.2:3301'
            }
        }
        too_long_threshold =;
        memtx = {
            slab_alloc_arena = ;
            slab_alloc_minimal= ;
            slab_alloc_factor = ;
        };
        wal =  {
            mode = snap_dir = ;
            fsync_delay = ;
            rows_per_wal = ;
            panic_on_error = ;
            rescan_delay = ;
            snap_io_rate_limit = ;
           };
            -- note: local_hot_standby is gone, it's always on
        };
    };

    mymodname = { -- settings for mymodname
    };

    myapp = { -- settings for myapp
    };

    iproto = {
        listen = {
            'tcp://localhost:3313/',
            'unix://tmp/tarantool-3313.sock',
        }
    };

    admin = {
        listen = {
            'unix://tmp/tarantool-admin.sock',
        }
    };
}
```

**Configuration file is optional!**

Configuration structure strongly corresponds to modules hierarchy.
All Tarantool modules has `box` prefix (e.g. `box.db`, `box.iproto`, `box.queue`, `box.http`, `box.shard`).

## Starting server (regular way)

```
box.load_cfg("myappconfig.lua")
box.background()
local db = require('box.db')
db.start()
require('box.iproto').start()
require('box.admin').start()
```

`box` has a shortcut that does same thing:

```
box.load_cfg('myappconfig.lua')
box.quickstart()
```

## Starting server (using LDAP configuration)

```
box.cfg = -- read cfg from the LDAP
box.quickstart()
```

## Starting server (for geeks)

```
box.set('custom_proc_title', 'blablalba')

local db = require('box.db')
db.set('wal.mode', 48)
db.set('slab_alloc_arena', 34)
db.start()

local iproto = require('box.iproto')
iproto.set('listen', { 'tcp://localhost:3313' })
iproto.start()


local admin = require('box.admin')
admin.set('listen', blablabla)
admin.start()
```

## Changing params in run-time

Set value:
```
modulename.set('configurationkey', value)
-- changes configuration value and also sets box.cfg.modulename.configurationkey = value
```

Get value

```
print(box.cfg.modulename.configurationkey)
```

## Printing configuration

`box.cfg` contains current configuration.

## Under the Hood

`modulename.start()` reads current configuration from `box.cfg` variable and updates his internal state.  `modulename.set(key, value)` changes some parameter on the fly or raises exception. `box.cfg.modulename.key` is also updated. Direct changes to box.cfg is prohibited (or simple ignored).
