# sophia lua bindings

## example

```lua
require(box.sophia)

env = box.sophia.create()
flags = bit.bor(box.sophia.SPO_RDWR)
env:ctl(box.sophia.SPDIR, flags, "./db")
env:open()
for key=1, 10 do print(env:set(tostring(key), tostring(key))) end
for key=1, 10 do print(env:get(tostring(key))) end
env:close()
```