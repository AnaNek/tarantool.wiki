Proposed changes for 1.6 release:

* box.fiber -> `require('fiber')`
* box.uuid() -> `require('uuid').bin()` and `require 'uuid'()`
* box.uuid_hex() -> `require('uuid').hex()`
* box.time64() => **remove**
* box.time() => `time()`
* box.cjson => `require('json')`
* box.ipc => `require('ipc')`
* box.net.sql('pg').* => `require('remote.pg').*`
* box.net.sql('mysql').* => `require('remote.mysql').*`
* box.net.box.new(xxx).connect => `require('remote.box').connect`
* box.net.self.* => `require('remote.box').self.*`
* box.dostring() => `eval()`
* box.socket => `require('socket')`
* box.session = `require('session')`
* bit => `require('bit')` - just remove the global variable
* yaml => `require('yaml')
* msgpack => `require('msgpack')
* tonumber64 => **remove**
* coroutine => **create a wrapper using our fibers**
* print => **remove** - use Lua built-in
* box.info.version => `require('server').version`
* box.info.build => `require('server').build`
* box.info.pid => `require('server').pid`
* box.info.uptime => `require('server').uptime`
* box.info.logger_pid => `require('server').logger_pid`
* box.info.uptime => `require('server').uptime`
* box.info.logger_pid => `require('server').logger_pid`
* box.cfg.* (all params that are not related to box) => `require('server').cfg`
* box.cfg.* (all params that are related to box) => `require('box').cfg`
* box.info.snapshot_pid => `require('box').snapshot_pid`
* box.info.lsn => `require('box').lsn`
* box.info.recovery_last_update => `require('box').recovery.last_update`
* box.info.recovery_lag => `require('box').recovery.lag`
* box => `require('box')` but also keep global variable for compatibility


