#Параметры командной строки

* `-c, --config=filename`: путь к файлу конфигурации;
* `-C, --cat=filename`: печать в текстовом виде бинарного лога, или снапшота;
* `-V, --version`: версия сервера (хэш ревизия git при сборке из репозитория);
* `-p, --create_pid`: создание pid file;
* `-v, --verbose`: увеличение количества отладочной информации в логах;
* `-D, --daemonize`: запуск сервера в качестве демона.

###Примеры

* `$ _debug/tarantool_silverbox --config my_tarantool.cfg --init_storage`: инициализация перед первым запуском
* `$ _debug/tarantool_silverbox --config my_tarantool.cfg --verbose`: запуск сервера
* `$ _debug/tarantool_silverbox --cat=00000000000391440000.xlog`: печать бинарных логов в текстовом виде