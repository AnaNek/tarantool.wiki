#Сборка

Сборка осуществляется с помощью утилиты GNU make. Текущая версия tarantool автоматически собирается с модулем silverbox.

Доступны следующие варианты сборки: 

Release: `$ make _release_box/tarantool_silverbox`

Включена максимальная оптимизация.

Debug: `$ make _debug_box/tarantool_silverbox`

Включена поддержка отладки.


Следующие переменные среды доступны для конфигурирования:

* `CC`: компилятор для сборки;
* `DEBUG`: дополнительная поддержка отладки; при `DEBUG=2` режим максимальной отладки;
* `HAVE_RAGEL`: ragel установлен;
* `HAVE_CONFETTI`: confetti установлен;
* `HAVE_GIT`: git установлен;
* `CORO_IMPL`: backend для `libcoro`.
