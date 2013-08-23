Два подхода для решения данной проблемы:

1. прописывать команды, которые будет python исполнять с помощью eval.
```
-- eval (cmd)
```
Вариант тяжел в отладке, написании кода. скорее всего придется создать набор функций(или класс), с которыми можно будет работать изнутри теста не зная ничего о том, что происходит вокруг теста.
Придется создать буфферный объект, который будет содержать в себе список серверов.

серверная часть:
```
class Buffer:
    create_server(name)
    select_server(name)
    delete_server(name)
    ...
```
из тестов вызывать так:
```
-- eval 'buf.rename_server('master', 'source')'
-- eval 'buf.stop_server('source')'
-- eval 'buf.setopt_server('source', 'var', 'source')'
-- eval 'buf.start_server('source')'
-- eval 'buf.create_server('replica')'
-- eval 'buf.setopt_server('replica', 'cfg', 'tarantool-replica.cfg')'
-- eval 'buf.setopt_server('replica, 'var', 'replica')'
-- eval 'buf.start_server('replica')'
...
```
2. прописывать команды в комментариях, которые будут парситься и выполняться.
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