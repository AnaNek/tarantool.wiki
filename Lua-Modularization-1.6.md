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

### Module `box`

* Most internal methods were hidden from the user (try to type 'box' in console).
* All non-database related stuffed converted to modules (see below).

### Module `fiber`

* box.fiber => fiber = require('fiber')
* box.ipc => merged into fiber module
* box.ipc.channel() => fiber = require('fiber'); fiber.channel()
* box.time() => fiber = require('fiber'); fiber.time()
* box.time64() => fiber = require('fiber'); fiber.time64()

See also https://github.com/tarantool/tarantool/issues/309 proposal.

### Module `session`

* box.session     => require('session')

See also https://github.com/tarantool/tarantool/issues/309 proposal.

### Module `socket`

* box.socket      => require('socket')

### Module `errno`

* box.errno       => require('errno')

### Module `errinj`

* box.errinj => require('errinj')

### Module `error`

WIP, see https://github.com/tarantool/tarantool/issues/318 proposal.

### Module `digest`

* box.digest      =>  require('digest')

### Module `uuid`

* box.uuid() => uuid = require('uuid'); uuid.bin() or uuid()
* box.uuid_hex() => uuid = require('uuid'); uuid.hex()

### Module `pickle`

Based on former box.pack/box.unpack functions.
See https://github.com/tarantool/tarantool/issues/130 proposal.

### Module `json`

* box.cjson       => json = require('json') <!-- cjson replaced with json

### Module `yaml` (NEW)

* yaml            => require('yaml')

See also https://github.com/tarantool/tarantool/issues/319.

### Module `msgpack`

msgpack         => require('msgpack')

### Module `pg`, `mysql`, `sql`

See https://github.com/tarantool/tarantool/issues/324 proposal.

### Module `box.net.box`

See https://github.com/tarantool/tarantool/issues/325 proposal.

### Other

* box.dostring() => dostring()
* box.coredump() => coredump() - see https://github.com/tarantool/tarantool/issues/326 ticket.


[require]: http://www.lua.org/manual/5.2/manual.html#pdf-require
[modules]: http://lua-users.org/wiki/ModulesTutorial

## Discussion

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


