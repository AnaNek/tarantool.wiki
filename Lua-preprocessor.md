префикс `--#` означает, что данная строчка-комментарий является директивой препроцессора.
директивы препроцессора имеют несколько основных категорий:

**общие директивы:**

` --# setopt delimiter ';' ` - директива установления разделителя строки.

**серверные директивы:**

` --# server create <name> ` - создать сервера с настройками по умолчанию записанными в suite.ini

` --# create server <name>`

` --# server start  <name> ` - запустить сервер

` --# start server <name>`

` --# server stop   <name> ` - остановить сервер

` --# stop server <name>`

` --# server mkcon  <name> ` - создать admin соединение к данному серверу (еще не активное)

` --# create connection <name-con> for <name-serv>`

Деплой сервера; один из нескольких вариантов:

~~1. ` --# server deploy <name> '<path/name to/of tarantool.cfg>' '<path/name to/of init.lua>' '<path to tarantool vardir>'`~~
~~2. ` --# server deploy <name> cfg='<path/name to/of tarantool.cfg>', init='<path/name to/of init.lua>', var='<path to tarantool vardir>'`~~
~~3. ` --# server deploy <name> cfg='<name of tarantool.cfg>', init='<name of init.lua>', var='<path to tarantool vardir>', src='<src of cfg and init>'`~~
~~4. ` --# server deploy <name>` and ` --# server setopt (key, 'value')` or ` --# server setopt key=value` or ` --# server setopt key value`~~

` --# deploy server <name> from '<src>' to '<path>' with cfg='<tarantool.cfg>' and init='<init.lua>'`

**Директивы соединений:**

` --# connection start   <name> ` - подсоединиться к серверу

` --# start connection <name>`

` --# connection stop    <name> ` - отсоединиться от сервера

` --# stop connection <name>`

` --# connection current <name> ` - гнать все команды начиная с этой через соединение `name`

` --# current connection <name>`
