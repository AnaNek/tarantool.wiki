префикс `--#` означает, что данная строчка-комментарий является директивой препроцессора.
директивы препроцессора имеют несколько основных категорий:

**общие директивы:**
* ` --# setopt delimiter <delimiter> ` - директива установления разделителя строки.

**серверные директивы:**
* ` --# create server <name> in <path> with configuration=<tarantool.cfg>, init=<init.lua>` - создать сервер с конфигом в `<tarantool.cfg>` и с `init.lua` в `<init.lua>`. При этом, если `<path>`, `<tarantool.cfg>` или `<init.lua>` - `None`, тогда берутся значения по умолчанию из `suite.ini`
* ` --# start server <name> ` - запустить сервер
* ` --# stop server <name> ` - остановить сервер
* ` --# deploy server <name> ` - деплой сервера

**Директивы соединений:**
* ` --# create connection <name-con> with <name-serv>` - создать соединение
* ` --# drop connection <name> ` - отсоединиться от сервера и удалить соединение
* ` --# set current connection <name> ` - переключиться(и посылать команды) на соединение `name`

`<name>` подходит под паттерн `[a-zA-Z0-9_]`; 
`<tarantool.cfg>`, `<init.lua>` и `<delimiter>` - путь к файлу начинающийся и заканчивающийся с одинарных кавычек
