. прописывать команды в комментариях, которые будут парситься и выполняться.
```
-- server (set|alias|rename|create|delete|start|stop|setopt) ..
-- connection (set|create|delete|setopt) .. 
```
создается и останавливается обязательно для данного сервера.
например:
для проверки репликации:
```
-- по умолчанию конфиг находится в tarantool.cfg а создается сервер master
-- server set master
-- server stop
-- server alias ('master', 'source')
-- server setopt ('var', 'source')
-- server start
-- server create replica
-- server set replica
-- server setopt ('cfg', 'tarantool-replica.cfg')
-- server setopt ('var', 'replica')
-- server start
...
```
для тестирования двух соединений:
```
-- server set master
-- connection create con1
-- connection set con1
box.select(0, 0, 1)
-- connection create con2
-- connection set con2
box.select(0, 0, 2)
-- connection stop con1
-- connection stop con2
```
префикс `--#` означает, что данная строчка-комментарий является директивой препроцессора.
директивы препроцессора имеют несколько основных категорий:

**общие директивы:**

` --# setopt delimiter ';' ` - директива установления разделителя строки.

**серверные директивы:**

` --# server create <name> ` - создать сервера с настройками по умолчанию записанными в suite.ini

` --# server start  <name> ` - запустить сервер

` --# server stop   <name> ` - остановить сервер

` --# server mkcon  <name> ` - создать admin соединение к данному серверу (еще не активное)

Деплой сервера; один из нескольких вариантов:

1.` --# server deploy <name> '<path/name to/of tarantool.cfg>' '<path/name to/of init.lua>' '<path to tarantool vardir>'`
2.` --# server deploy <name> cfg='<path/name to/of tarantool.cfg>', init='<path/name to/of init.lua>', var='<path to tarantool vardir>'`
3.` --# server deploy <name> cfg='<name of tarantool.cfg>', init='<name of init.lua>', var='<path to tarantool vardir>', src='<src of cfg and init>'`
4.` --# server deploy <name>` and ` --# server setopt (key, 'value')` or ` --# server setopt key=value` or ` --# server setopt key value`

**Директивы соединений:**

` --# connection start   <name> ` - подсоединиться к серверу

` --# connection stop    <name> ` - отсоединиться от сервера

` --# connection current <name> ` - гнать все команды начиная с этой через соединение `name`
`<name>` для соединений может быть `<server_name>.<connection_name>` или `<connection_name>`
