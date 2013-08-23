# Tarantool Test framework (we will call it TT)
Basic conceptions:
Test Suite - 
Test - The lowest executed part of framework, associated with the file with name fitting the pattern ```*.test(.py|.lua)?```
## Test Suite
definition - aggregation of tests, that stored in one directory with the suite.ini file.
suite.ini file is basic ini file, that contains 
## Tests
TT supports three types of tests:
* Python tests (files fitting the pattern ```*.test.py```)
* Lua tests (files fitting the pattern ```*.test.lua```)
* Unit tests (files fitting the pattern ```*.test```, but stored in folder ```unit```)

## Test Suite
Набор тестов, которые лежат в одной папке, вместе с suite.ini. В свою очередь suite.ini это обычный ini-файл, состоящий из одной секции [default] и, в ней, набора полей:
* ```core``` - может являться tarantool или unit
* ```description``` - описание test suite
* ```config``` - путь и имя к основному cfg-файлу tarantool
* ```init_lua``` - путь и имя к файлу init.lua
* ```disabled``` - тесты, которые будут пропущены
* ```release_disabled``` - тесты, которые будут пропущены в release-сборке
* ```valgrind_disabled``` - тесты, которые будут пропущены при тестировании с valgrind
* ```lua_libs``` - пути и имена lua файлов, которые будут скопированы в директорию с тестами 
все файлы, которые перечисляются в последних четырех пунктах должны представлять собой набор строк, разделенных на пробелы, например```lua_libs = lua/1.lua lua/2.lua lua/3.lua```; так что нужно избегать ставить запятые между записями и избегать пробелах в пути/названии файла.
Test suite, где ```core``` это 
* ```tarantool``` представляет собой набор функциональных тестов (тестов, которые требует от запуска Tarantool), которые написаны на Python или Lua. По умолчанию создается сервер, который доступен напрямую из Python и через препроцессор в Lua, как именно - будет описано далее.
* ```unit``` представляют собой набор юнит-тестов, которые не требуют запуска Tarantool, то есть проверяют работу отдельных компонент, например rope-строк, hash-таблиц, avl-дерева и др.
## Test
Каждый тест состоит из файла вида ```*.test(.lua|.py)?```, ```*.result``` и, если есть условие при котором нужно пропустить тест, то ```*.skipcond``` (обязательно написанный на Python). Test-файл исполняется и записывается в файл с расширением ```reject```, сравнивается с ```result``` файлом и, если есть различие, выбрасывается исключение о том, что файлы отличаются; ```reject``` файл остается в одной папке с ```result``` [файлом][1].
1. Python tests (тесты вида *.test.py):
Самый старый и универсальный вид тестов, позволяет получить доступ к первичному порту и написание iproto комманд с помощью sql, отправку комманд по протоколу memcached и доступ к admin console.
    * ```iproto``` - класс ```BoxConnection```, изначально объект называется ```box``` у сервера. BoxConnection занимается конвертацией подмножества SQL кода в комманды бинарного протокола IProto и деконвертацией ответа от сервера.
    * ```memcached``` - класс ```MemcachedConnection```, изначально объект называется ```memcached```.
    * ```admin``` - класс ```AdminConnection```, изначально объект называется ```admin```.

Все три описанных выше объекта наследуются от TarantoolConnection и занимаются тем, что получают на вход строку(с помощью метода ```__execute__```) каким-то образом обрабатывают ее и отправляют на сервер, получают ответ и, в зависимости от флага ```silent```, выводят комманду и ответ сервера.

# Appendix A. Python API.
### TarantoolConnection - Базовый класс для всех видов соединений.
* constructor - arguments
```

class TarantoolConnectio
    __init__(self, host, port)
    connect(self)
    disconnect(self)
    
BoxConnection(TarantoolConnection):
__init__(self, host, port)
connect(self)
disconnect(self)

```