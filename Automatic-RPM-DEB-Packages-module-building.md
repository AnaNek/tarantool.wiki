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

Currently supported VCS: `GIT`

Fields:

* `package` - name of package, without `tarantool-` prefix. (MANDATORY)
* `version` - version of your package. It is `<package_version>-<revision>`, where `package_version` may be anything, but revision is a natural number. `package_version` may be `scm`(reduction of 'Source Code Management') - used for bleeding edge rockspecs (we'll talk about types of rockspecs later) (MANDATORY)
* `source` - must be table with listed fields (MANDATORY):
    * `source.url` - is path to VCS repo or `.tar.*/.zip` archives. (MANDATORY)
    * `source.branch` - is a branch to checkout (for VCS).
    * `source.tag` - is a tag to checkout (for VCS).
    * `source.md5` - is a md5 of archive.
    * `source.file` - is a file name to download archive to.
    * `source.dir` - is the name for directory to unpack archive to.
* `description` - must be table with listed fields (MANDATORY):
    * `summary` - short, one-line description of project
    * `homepage` - home-page of this project
    * `license` - license under which product is distributed
    * `maintainer` - one, who wrote this spec
    * `details` - a detailed description of module
* `build` - must be table with listed fields (MANDATORY): 
    * `type` - currently supported only `builtin` OR `command` with modules field.
    * `c99` - module must be built with support of `--std=c99`
    * 


Composer of rockspec must stick to some rules:

[http_rspc]: https://github.com/tarantool/rocks/blob/gh-pages/http-scm-1.rockspec
