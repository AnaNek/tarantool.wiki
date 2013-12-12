## Overview

Lua has great possibilities for extending via [modules]. Since we want our users to write new modules (a **lot of** new modules!) we first have to start writing it in the right way. Let's make a small step forward! All our builtin parts and subsystems become **modules**.

I propose to move all built-in parts from global variables and `box` namespace to Lua Modules paradigm. After implementing this proposal both built-in and user modules will look consistently and uniformly. Any module can be loaded by invoking standard `require` function which is documented in any Lua book.

## Details

The primary function that used to work with modules is `require` [require]. This function usually used to load modules from the disk using configured paths (`package.path` and `package.cpath`). However, you do not have to move your code from the server binary to separate libraries. `require` has cache and the cache can be accessed directly from Lua code.  All you need is to set `package.loaded.xxx = mymod` instead of `xxx = mymod`. That's all! Very simple and easy to implement.

Let's see a step-by-step example. Assume that you have some module that assigned to a global variable:

    > mymod = {}
    > mymod.hello = function() print("Hello world") end

Just set package.loaded with the module table:

    > package.loaded.mymod = mymod

And then remove the global reference:

    > mymod = nil
    > =mymod
    nil

That's it:

    > =require('mymod')
    table: 0x41118f60                                                                                                                                            
    > =require('mymod').hello()
    Hello world     

A user can store a result of `require` to an arbitrary variable, e.g. `mm = require('mymod'); mm.hello()`.
If you are making a new Lua module please control that it do not use global variables to avoid clashes in _G namespace. An internal state must always be stored in `local` variables.

## List of Changes

Modularization:

* `box.fiber` -> `require('fiber')`
* `box.cjson` => `require('json')`
* `box.ipc` => `require('ipc')`
* `box.net.sql.connect('pg', ...)` => `require('remote.pg').connect(...)`
* `box.net.sql.connect('mysql', ...)` => `require('remote.mysql').connect(...)`
* `box.net.box.new(xxx).connect(...)` => `require('remote.box').connect(...)`
* `box.net.self` => `require('remote.box').self`
* `box.socket` => `require('socket')`
* `box.session` = `require('session')`
* `bit` => `require('bit')` - just remove the global variable
* `yaml` => `require('yaml')`
* `msgpack` => `require('msgpack')`
* `box.uuid()` -> `require('uuid').bin()` and `require 'uuid'()`
* `box.uuid_hex()` -> `require('uuid').hex()`
* `box.info.version` => `require('server').info.version`
* `box.info.build` => `require('server').info.build`
* `box.info.pid` => `require('server').info.pid`
* `box.info.uptime` => `require('server').info.uptime`
* `box.info.logger_pid` => `require('server').info.logger_pid`
* `box.info.uptime` => `require('server').info.uptime`
* `box.cfg.*` do not touch (see #138)
* `box.info.snapshot_pid` => `require('box').snapshot_pid`
* `box.info.lsn` => `require('box').lsn`
* `box.info.recovery_last_update` => `require('box').recovery.last_update`
* `box.info.recovery_lag` => `require('box').recovery.lag`
* `box` => `require('box')` but please also keep a global variable for compatibility (discussion?)

Move to global namespace:

* `box.dostring()` => `eval()`
* `box.time()` => `time()`

[require]: http://www.lua.org/manual/5.2/manual.html#pdf-require
[modules]: http://lua-users.org/wiki/ModulesTutorial


@kostja: 

Lua doesn't have a concept on namespaces in modules, i.e. ther is no java.util.package or Python tarantool.connection. Yet for effective module management one needs to put them into a hierarchy,
rather than use a flat namespace. We need to address this too in this proposal, adopt the current
best practice in the Lua community.

@rtsisyk:

Lua supports hierarchical modules!

```lua
> =package.path
/usr/local/share/lua/5.1/?.lua;/usr/local/share/lua/5.1/?/init.lua
```

* `require("tarantool")` will try to load ${path}/tarantool.lua or ${path}/tarantool/init.lua
* `require("tarantool.queue")` will try to load ${path}/tarantool/queue.lua or ${path}/tarantool/queue/init.lua

Therefore, it is possible to put all our modules to "tarantool" namespace.

Please note that `require("tarantool").queue` is not equivalent to `require("tarantool.queue")`. However, this behavior can be emulated using metatables (I saw such technique in one of Lua libraries).


