* Версионированное кросс-тестирование
* Коннектор на Lua -> NGINX
* Tarantool в качестве бекэнда для nginx
* Вынуть создание портов из BOX в Lua, добавить(?? udp, unix)
* Тесты на клиент
* Распараллеливание сборки LuaJIT
* Бенчмарк памяти используя YCSB
* Переоформить YCSB бенчмарк.
* Распараллеливание тестов

* 94, 103, 104, TRAVIS-CI


```
tarantool client.
  -h, --host <host name>  server address
  -p, --port <port number>server port
  -a, --admin-port <port number>server admin port
  -C, --cat <file name>   print xlog or snapshot file content
  -P, --play <file name>  replay xlog file to the specified server
  -S, --space <space number>filter by space number
  -F, --from <log serial number>start xlog file from the specified lsn
  -T, --to <log serial number>stop on specified xlog lsn
  -M, --format <name>     cat output format (tarantool, raw)
  -H, --header            add file headers for the raw output
  -R, --rpl <log serial number>act as replica for the specified server
  -B, --bin               print STR in lua printer instead of NUM32 and NUM64,
                          except arithmetic update arguments
  -D, --delim <delim>     if you use --cat, then it will add delim to an end of
                          every line of your Lua file, when used at CLI start
                          of client, then it's replacement of setopt
                          delim='<delim>' command
  -?, --help              display this help and exit
  -V, --version           display version information and exit

```