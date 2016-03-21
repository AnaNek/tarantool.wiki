Bindings are mostly identical to the original api, which is documented here [http://sphia.org/documentation.html](http://sphia.org/documentation.html).

Exception is that box.sophia.create() should be used to create a database environment.

Following functions are supported:

```lua
rc = env:open()
rc = env:close()
rc = env:ctl(opt, ...)
string = env:error()
rc = env:set(key_string, value_string)
value_string = env:get(key)
rc = env:delete(key)
```

Where rc is either 0 on success, or -1 on error. In case of error, env:error() function can
be used to get error description.

Example:

```lua
require(box.sophia)

env = box.sophia.create()
flags = bit.bor(box.sophia.SPO_RDWR, box.sophia.SPO_CREAT)
env:ctl(box.sophia.SPDIR, flags, "./db")
env:open()
env:set("key", "value")
print(env:get("key"))
env:close()
```