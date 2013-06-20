# Пишем плагины для тарантула

С недавних пор в тарантуле кроме возможности писать собственные lua-модули
появилась так же возможность писать плагины на языке C. С помощью этих
плагинов можно реализовать дополнительный функционал, которого изначально
нет в тарантуле. Например к тарантулу теперь легко "прикрутить" дополнительный
протокол, добавить возможность интеграции с другими системами итп.

Первые два написанных плагина для тарантула - коннекторы к популярным
базам данных - Postgresql и MySQL.

теперь из хранимой процедуры можно работать с этими
базами данных. Например так может выглядеть процедура, перекладывающая
какие-то данные из БД MySQL в спейс тарантула:

```lua

local dbh = box.net.sql.connect('mysql', 'host', port, user, password, database)

local cards = dbh:select('SELECT * FROM cards WHERE time > ?', box.time())

for i, card in pairs(cards) do
	box.replace(space, card.id, card.name, card.title)
end

```

Но вернемся к плагинам в тарантуле.

Что нужно чтобы написать свой плагин? Разберем на простом примере. Допустим
у нас есть в lua-проекте на тарантуле некий счетчик и мы хотим значение
этого счетчика периодически передавать нашей системе мониторинга.
Предположим что протокол передачи/соединения с сервером мониторинга реализован
во внешней библиотеке, написанной на C и перереализовывать это на lua мы не
хотим, а хотим дать возможность пользоваться этой библиотекой из тарантула.

итак определимся с исходными данными:

итак:

* имеем внешнюю библиотеку: `libmonitor`
* имеем хидеры к ней: `monitor.h`

использование примерно такое:

```c++
#include <monitor.h>

struct monitor *mon = mon_connect("host", "auth");

mon_push(mon, value);

mon_close(mon);
```

Оба метода, `mon_connect` и `mon_push` - "блокирующие", то есть дожидаются
завершения установления соединения. Вопросы обработки ошибок библиотеки
оставляем за рамками статьи.

Итак начинаем делать плагин:

## 1. Забираем дерево тарантула к себе
```cmd
git clone git@github.com:mailru/tarantool.git
```
## 2. Добавляем каталог `src/plugins/monitor`
## 3. Добавляем директивы в src/plugins/CMakeLists.txt:
```cmake
	add_subdirectory(monitor)
```
## 4. Создаем cmake-директивы, которые будут собирать наш плагин
(файл `src/plugins/monitor/CMakeLists.txt`):
```cmake
add_library(monitor SHARED monitor.cc)
install(TARGETS monitor LIBRARY DESTINATION ${PLUGIN_DIR})
```
Первая директива говорит что весь наш плагин будет упакован в 'so'-файл
с именем `libmonitor.so` и создан на базе файла `monitor.cc` (который мы
создадим ниже). Вторая директива говорит о том что make install будет устанавливать эту
библиотеку в тот же каталог куда устанавливаются все плагины.

## 5. собственно пишем плагин.
Каждый плагин для тарантула может использовать произвольные инструменты
внутри тарантула (см. заголовочные файлы из директории `include`, а так
же C/C++-файлы из директории `src`), для корректной работы плагин должен
минимально задекларировать следующие вещи:

 * Имя плагина
 * Версия плагина (целое число)
 * Инициализационная функция
 * Возможно несколько дополнительных параметров.

для декларации этих параметров используется макрос `DECLARE_PLUGIN`.
Итак, напишем наш плагин:


```c++
extern "C" {
        #include <lua.h>
        #include <lauxlib.h>
        #include <lualib.h>
}

#include <plugin.h>
#include <monitor.h>
#include <coeio.h>
#include <tarantool_ev.h>

static ssize_t
my_mon_connect(va_list ap)
{
	struct monitor **mon = va_arg(ap, typeof(mon));
	const char *host = va_arg(ap, typeof(host));
	const char *auth = va_arg(ap, typeof(auth));
	*mon = mon_connect(host, auth);
	return 0;
}

static ssize_t
my_mon_push(va_list ap)
{
	struct monitor **mon = va_arg(ap, typeof(mon));
	int value = va_arg(ap, typeof(value));
	mon_push(mon, value);
	return 0;
}


static int
lua_mon_send(struct lua_State *L)
{
	struct monitor *mon = *(struct monitor **)lua_touserdata(L, 1);
	int value = lua_tointeger(L, 2);

	coeio_custom(my_mon_push, TIMEOUT_INFINITY, mon, value);
	return 0;

}

static int
lua_mon_close(struct lua_State *L)
{
	struct monitor *mon = *(struct monitor **)lua_touserdata(L, 1);
	mon_close(mon);
}

static int
lua_mon_connect(struct lua_State *L)
{
	const char *host = lua_tostring(L, 1);
	const char *auth = lua_tostring(L, 2);

	struct monitor *mon = NULL;
	coeio_custom(my_mon_connect, TIMEOUT_INFINITY, &mon, host, auth);

	struct monitor **ptr = (struct monitor **)lua_newuserdata(sizeof(mon));
	ptr[0] = mon;

	lua_newtable(L);
	
	/* "деструктор" */
	lua_pushstring(L, "__gc");
	lua_pushcfunction(L, lua_mon_close);
	lua_rawset(L, -3);

	/* метод отправки данных */
	lua_pushstring(L, "__call");
	lua_pushcfunction(L, lua_mon_send);
	lua_rawset(L, -3);

	/* метатаблица для установленного соединения */
	lua_setmetatable(L, -2);

	return 1;
}

static void
init (struct lua_State *L)
{
	lua_pushcfunction(L, lua_mon_connect);
	lua_setfield(L, LUA_GLOBALSINDEX, "mon_connect");

}

DECLARE_PLUGIN("monitor", 1, init, NULL);

```

Итак, что мы видим в данном плагине:

 1. Заголовочные файлы `lua*.h` позволяют оперировать контекстом Lua из
нашего плагина (подробнее см. документацию на lua и luajit)
 2. `plugin.h` определяем макрос `DECLARE_PLUGIN`
 3. `monitor.h` описан выше
 4. `coeio.h` - интерфейс доступа к блокирующим операциям из событийной
 5. `tarantool_ev.h` - константа `TIMEOUT_INFINITY`
машины тарантула.

Работа плагина начинается с функции `init`. Эта функция вызывается в момент
инициализации плагина. Ей передается lua-контекст тарантула. В этой функции
мы регистрируем глобальную функцию `mon_connect`, которую в дальнейшем
можно использовать в наших хранимых процедурах:

```lua

	local mon = mon_connect(host, auth) -- приконнектиться к монитору
	mon(123)	-- отправить число 123 в монитор
	mon(234)	-- отправить число 234 в монитор
```

При вызове функции `mon_connect` в lua, будет неявно вызвана функция
`lua_mon_connect`. Которая при помощи `coeio_custom` сделает блокирующий
вызов `mon_connect` и результаты преобразует в lua-объект с двумя метаметодами:

 * `__gc` - деструктор, вызывает `mon_close`
 * `__call` - будет вызывать `mon_push`


## 6. Компилируем плагин и тарантул:

```cmd
	cmake .
	make
```

В каталоге `src/plugins/monitor` будет собран плагин `libmonitor.so`.


## 7. Замечания и примечания.

 * Тарантул загружает плагины из директории, определяемой стандартным префиксом
`cmake` (обычно `/usr{/local}/lib/tarantool`), а так же по путям, определенным
в переменной окружения `TARANTOOL_PLUGIN_DIR`
 * По факту загрузки каждого плагина в логе тарантула имеется соответствующая
запись.
 * Мониторить загруженные плагины можно используя команду `show plugins`
командного интерфейса.
