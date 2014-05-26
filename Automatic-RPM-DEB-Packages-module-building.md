We write system for building LUA rockspec modules into `*.RPM's` and `*.DEB's`. It's fork of luarocks with added c99 and binary packing:

Rockspec is a set of fields, that defines a package in a way, like python's `setup.py`, perl's `Makefile.PL` or RPM's 'RPM.spec'. For example we'll take [http-scm-1.rockspec][http_rspc]:

```
package = 'http'
version = 'scm-1'
source = {
    url = 'git://github.com/tarantool/http.git',
    branch = 'master',
}
description = {
    summary = "Tarantool module for HTTP client/server.",
    homepage = 'https://github.com/tarantool/http/',
    license = 'BSD',
}
dependencies = {
    'lua >= 5.1'
}
build = {
    type = 'builtin',

    modules = {
        ['box.http.lib'] = 'src/lib.c',
        ['box.http.client'] = 'src/client.lua',
        ['box.http.server'] = 'src/server.lua',
        ['box.http.mime_types'] = 'src/mime_types.lua',
        ['box.http.codes'] = 'src/codes.lua',
    },
    c99 = true,
}
```

Composer of rockspec must stick to some rules:

[http_rspc]: https://github.com/tarantool/rocks/blob/gh-pages/http-scm-1.rockspec