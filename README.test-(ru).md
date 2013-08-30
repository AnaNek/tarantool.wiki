# Tarantool Test framework (we will call it TT)
## Test Suite
Набор тестов, которые лежат в одной папке, вместе с suite.ini. В свою очередь suite.ini это обычный ini-файл, состоящий из одной секции [default] и, в ней, набора полей:
* `core`
* `description` - описание test suite
* `config` - путь и имя к основному cfg-файлу tarantool
* `init_lua` - путь и имя к файлу init.lua
* `disabled` - тесты, которые будут пропущены
* `release_disabled` - тесты, которые будут пропущены в release-сборке
* `valgrind_disabled` - тесты, которые будут пропущены при тестировании с valgrind
* `lua_libs` - пути и имена lua файлов, которые будут скопированы в директорию с тестами 
все файлы, которые перечисляются в последних четырех пунктах должны представлять собой набор строк, разделенных на пробелы, например`lua_libs = lua/1.lua lua/2.lua lua/3.lua`; так что нужно избегать ставить запятые между записями и избегать пробелов в пути/названии файла.

Параметр `core` может являться: 
* `tarantool`, тогда test suite представляет собой набор функциональных тестов (тестов, которые требует от запуска Tarantool), которые написаны на Python или Lua. По умолчанию создается сервер, который доступен напрямую из Python и через препроцессор в Lua, как именно - будет описано далее.
* `unit`, тогда test suite представляeт собой набор юнит-тестов, которые не требуют запуска Tarantool, то есть проверяют работу отдельных компонент, например rope-строк, hash-таблиц, avl-дерева и др.

## Test
Каждый тест состоит из файла вида `*.test(.lua|.py)?`, `*.result` и, если есть условие при котором нужно пропустить тест, то `*.skipcond` (обязательно написанный на Python). 
Test-файл исполняется и записывается в файл с расширением `reject`, сравнивается с `result` файлом и, если есть различие, выбрасывается исключение о том, что файлы отличаются; `reject` файл остается в одной папке с `result` файлом.
### Python
Тесты вида `*.test.py`. Самый старый и универсальный вид тестов, позволяет получить доступ к первичному порту и написание `IProto` комманд с помощью подмножества `SQL`, отправку комманд по протоколу `Memcached` и доступ к admin console.
Все три описанных ниже объекта наследуются от TarantoolConnection и занимаются тем, что получают на вход строку(с помощью метода `__execute__`) каким-то образом обрабатывают ее и отправляют на сервер, получают ответ и, в зависимости от флага `silent`, выводят комманду и ответ сервера.
* `iproto` - класс `BoxConnection`, изначально объект называется `box` у сервера. BoxConnection занимается конвертацией подмножества SQL кода в комманды бинарного протокола IProto и деконвертацией ответа от сервера.
* `memcached` - класс `MemcachedConnection`, изначально объект называется `memcached`.
* `admin` - класс `AdminConnection`, изначально объект называется `admin`.

**Пример:**
```python
import os
import time

from lib.admin_connection import AdminConnection
from lib.tarantool_server import TarantoolServer
master = server
admin("box.info.lsn") # equivalent to master.admin("box.info.lsn") and server.admin(...)
memcached("set 1 0 0 5\r\ngood1\r\n", silent=True)
sql("select * from t0 where k0=1")
replica = TarantoolServer()
replica.deploy('temp/replica.cfg',
                   server.find_exe(self.args.builddir),
                   os.path.join(self.args.vardir, "replica"))
master.admin("box.insert(0, 1, 'hello')")
time.sleep(1)
replica.admin("box.select(0, 0, 1)")
con2 = AdminConnection('localhost', server.admin_port)
con2("box.info.lsn")
replica.stop()
replica.cleanup(True)
con2.disconnect()
```
с таким результатом:
```yaml
box.info.lsn
---
 - 1
...
select * from t0 where k0=1
No match
box.insert(0, 1, 'hello')
---
 - 1: {'hello'}
...
box.select(0, 0, 1)
---
...
box.info.lsn
---
 - 3
...
```

### Lua
Тесты вида `*.test.lua`. Эти тесты могут взаимодействовать только с admin console, но поддерживают некоторые опции препроцессора, например `delimiter`. На сервер отправляются строки, разделенные разделителем в конце строки. Изначально разделитель является пустой строкой, поэтому данные отправляются на сервер построчно, например:
```
box.insert(0, 1, 'hello')
box.select(0, 0, 1)
--# setopt delimiter ';'
function test()
    return 1
end;
print(test());
--# setopt delimiter ''
print(test())
```
будет исполняться так:
`box.insert(0, 1, 'hello')` вернет
```yaml
---
1 : {'hello'}
...
```
`box.select(0, 0, 1)` вернет
```yaml
---
1 : {'hello'}
...
```
`--# setopt delimiter ';'`, который поменяет разделитель на `;\n`
потом
```yaml
function test()
    return 1
end;
```
возвращающий
```yaml
---
...
```
`print(test());` вернет
```yaml
---
1
...
```
`--# setopt delimiter ''`, который вернет разделителем `\n`
`print(test())` вернет
```yaml
---
1
...
```

**Описание препроцессора:** Префикс `--#` означает, что данная строчка-комментарий является директивой препроцессора.
директивы препроцессора имеют несколько основных категорий:

__Общие директивы:__
* ` --# setopt delimiter <delimiter> ` - директива установления разделителя строки.

__Серверные директивы:__
* ` --# create server <name> with [configuration=<tarantool.cfg>[, init=<init.lua>]]` - создать сервер с конфигом в `<tarantool.cfg>` и с `init.lua` в `<init.lua>`. При этом, если `<path>`, `<tarantool.cfg>` или `<init.lua>` - `None`, тогда берутся значения по умолчанию из `suite.ini` (использовать вместо deploy)
* ` --# start server <name> ` - запустить сервер
* ` --# stop server <name> ` - остановить сервер
* ` --# deploy server <name> ` - деплой сервера (не юзабельна, пока)
* ` --# reconfigure server <name> with [configuration=<tarantool.cfg>[, init=<init.lua>]]`
* ` --# cleanup server <name> ` - подчищаем за сервером

В случае, если `reconfigure` зовется с `init=...`, тогда сервер перезапускается, иначе вызывается `box.cfg_reload()`.
В случае отсутствия `configuration` и `init` в `create server` и `reconfigure server` будет испольняться с `configuration=<base suite cfg file>`

__Директивы соединений:__
* ` --# create connection <name-con> to <name-serv>` - создать соединение
* ` --# drop connection <name> ` - отсоединиться от сервера и удалить соединение
* ` --# set current connection <name> ` - переключиться(и посылать команды) на соединение `name`

__Директивы фильтров:__
* ` --# push filter <regexp> to <regexp> ` - добавить фильтр строк
* ` --# pop filter ` - убрать последний добавленный фильтр
* ` --# clear filters ` - очистить буффер фильтров строк

`<name>` подходит под паттерн `[a-zA-Z0-9_]`;
`<tarantool.cfg>`, `<init.lua>` - путь к файлу начинающийся и заканчивающийся кавычками, относительно test-run.py или абсолютный путь(начинается с `\`, но не стоит использовать);
`<delimiter>`, <regexp> - строка начинающая и заканчивающаяся кавычками