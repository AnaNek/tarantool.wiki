## box.errno

Пакет содержит набор для работы с `(7) errno.h` из lua.

содержит следующие функции и методы:

* `box.errno()` - возвращает/устанавливает код последней ошибки
* `box.errno.E*` - содержит константы, соответствующие кодам ошибок из `(7) errno.h` (например `box.errno.EBUSY`)
* `box.errno.strerror(code)` - возвращает строковое описание ошибки по ее коду



## Резолвинг адресов

```lua

box.socket.getaddrinfo(host, port[, timeout][, hints ])

```

Возвращает табличку вида:

```lua
{
  { host = '127.0.0.1', port = 8080, family = 'AF_INET', type = 'SOCK_STREAM', protocol = 'tcp' },
  { host = '::1', port = 8080, family = 'AF_INET6', type = 'SOCK_STREAM', protocol = 'tcp' },
  ...
}

```

где `hints` - табличка со следующими возможными полями:

`family` - семейство протоколов (строковая константа AF_INET, AF_UNIX, итп)
`type` - тип сокета (строковая константа SOCK_STREAM, SOCK_DGRAM итп)
`protocol` - название протокола (строковая константа: tcp, ip, итп)
`flags` - таблица список флагов (строковые константы: AI_*)

Любой элемент таблички можно использовать для создания нового сокета.

Возвращает таблицу с результатами, либо `nil` в случае ошибки.
Код ошибки можно определить используя `box.errno()`

## Создание сокета

```lua

s = box.socket(domain, type, protocol)

```
Домен, тип, протокол - **текстовые** константы аналогичные описанию `man 2 socket`, а так же в файле `/etc/protocols`

Возвращает объект-сокет, либо nil в случае ошибки.

В случае ошибки код и текстовое описание ошибки можно получить используя вызовы:
`box.socket:errno()` и `box.socket:error()`

Пример

```lua

local socket = box.socket('AF_INET', 'SOCK_STREAM', 'tcp')

```


Все остальные операции с сокетами осуществляются при помощи методов:

## `s:errno()`, `s:error()`

Код и текст последней ошибки, связанной с сокетом.

## `s:sysconnect(host, port)`

Осуществляет коннект к хосту с указанным адресом. `host`, `port` - обязаны быть низкоуровневым адресом (IPv4, IPv6 или UNIX Path).

```lua

  local s = box.socket('PF_INET', 'SOCK_STREAM', 'tcp')
  if not s:sysconnect('127.0.0.1', 80) then
     error("Can't connect to server '127.0.0.1:80': " .. s:error())
  end
  s:write("HEAD / HTTP/1.1\r\nHost: mail.ru\r\nConnection: close\r\n\r\n")
  return s:readline({ "\r\n\r\n", "\n\n" })

```

## `s:sysread(count)`

Низкоуровневое чтение (системный вызов). Возвращает строку (возможно пустую) с прочитанными данными.
В случае ошибки возвращает `nil`. Может заблокировать работу текущего потока в случае, если сокет не помечен, как "неблокирующий".

```lua

local data = s:sysread(4096)
if data == nil then
	error(s:error())
end
buf = buf .. data

```

## `s:syswrite(string)`

Низкоуровневая запись. Возвращает длину реально записанных данных, либо `nil` в случае ошибки.
Может заблокировать работу текущего потока, если сокет не помечен как "неблокирующий".


```lua

local sent = s:syswrite('Hello, world')
if sent == nil then
	error(s:error())
end


```


## `s:nonblock([flag])`

Позволяет установить/снять/получить флаг неблокирующего ввода-вывода для сокета.
Возвращает текущее значение флага.

## `s:close()`

Закрывает сокет. Возвращает значение `true` или `false` в зависимости от успеха операции.

## `s:shutdown(how)`

Частичное закрытие сокета. Возвращает значение `true` или `false` в зависимости от успеха операции.
Параметр `how` может принимать следующие значения:

* `R` или `READ` или `0` - закрыть сокет для чтения
* `W` или `WRITE` или `1` - закрыть сокет для записи
* `RW` или `READ_WRITE` или `2` - закрыть сокет и для чтения и для записи.

## `s:sysbind(host, port)` 

Биндит сокет к хосту/порту. Хост и порт должны быть строками не требующими DNS-преобразования (аналогично методу `:sysconnect`).
Возвращает `true` или `false` в зависимости от успешности операции.

## `s:listen(backlog)`

Указывает на необходимость слушать соединения на сокете (подробности в `man 2 listen`). Возвращает `true` в случае 
успеха и `false` в случае ошибки.


## `s:accept()`

Принимает соединение. Возвращает новый сокет или `nil` в случае ошибки. Может заблокировать текущий поток в случае если сокет не помечен как "неблокирующий". Необхобимо отметить, что установка флага режима "блокирующий/не блокирующий" для нового сокета зависит от операционной системы, поэтому возможно необходимо в явной форме после этого метода вызвать метод `s:nonblock(true|false)`

## `s:setsockopt(level, name, value)` и `s:getsockopt(level, name)`

Позволяет манипулировать флагами сокета (см `man setsockopt` и `man getsockopt`). Поддерживаются следующие флаги: `SO_ACCEPTCONN`,  `SO_BINDTODEVICE`, `SO_BROADCAST`,  `SO_BSDCOMPAT`,   `SO_DEBUG`,       `SO_DOMAIN`,      `SO_ERROR`,       `SO_DONTROUTE`,   `SO_KEEPALIVE`,   `SO_MARK`,        `SO_OOBINLINE`,   `SO_PASSCRED`,    `SO_PEERCRED`,    `SO_PRIORITY`,    `SO_PROTOCOL`,    `SO_RCVBUF`,      `SO_RCVBUFFORCE`, `SO_RCVLOWAT`,    `SO_SNDLOWAT`,    `SO_RCVTIMEO`,    `SO_SNDTIMEO`,    `SO_REUSEADDR`,   `SO_SNDBUF`,      `SO_SNDBUFFORCE`, `SO_TIMESTAMP`,   `SO_TYPE`. Манипуляции с флагом `SO_LINGER` вынесены в отдельный метод: `so:linger(active, timeout)`


## `s:readable([timeout])`

Блокирует текущий файбер до того момента пока сокет не станет доступным для чтения (либо до тех пор пока таймаут не истечет). Возвращает `true` в случае, если сокет доступен для чтения, `false` в случае, если произошел таймаут или ошибка сокета.

## `s:writable([timeout])`

Блокирует текущий файбер до того момента пока сокет не станет доступным для записи (либо до тех пор пока таймаут не истечет). Возвращает `true` в случае, если сокет доступен для записи, `false` в случае, если произошел таймаут или ошибка сокета.

## `s:wait([timeout])`

Блокирует текущий файбер до тех пор пока сокет не станет доступным для записи или чтения. Возвращает строку `R`, `W`, `RW` - описывающую состояние сокета или `nil` в случае таймаута.

## `s:read([len[, timeout]])`

Надстройка над методом `s:sysread()`
Читает данные из сокета до тех пор пока не будет достигнуто одно из условий:

* Количество прочитанных не достигнет указанного
* Не будет достигнут `eof` (очередной `sysread` вернет нулевое количество байт)
* Не будет достигнут таймаут
* Не произойдет ошибка при чтении

В случае успешного чтения возвращается строка с прочитанными байтами.
В противном случае возвращается `nil`

Особенности:

* Чтение производится во внутренний буффер `s.rbuf`
* При наличии непрочитанных данных в `s.rbuf` эти данные могут быть использованы при последующих чтениях в методах `s:read` и `s:readline` (но не в `s:sysread`)
* Метод `s:sysread()` игнорирует байты в буфере `s.rbuf`

## `s:readline([len], [eols], [timeout])`

Надстройка над `s:sysread`.

Читает до тех пор пока:

* Не будет вычитана строка, оканчивающаяся одним из маркеров в передаваемой таблице `eols`
* Не будет достигнут `eof` (очередной `s:sysread` вернет нулевую строку)
* Не будет достигнут таймаут
* Не будет достигнуто ограничение по размеру

В случае успеха возвращает строку с прочитанными данными.
В случае неудачи (таймаут, ошибка сокета) возвращается `nil`

Наряду с функцией `s:read` использует буферизацию `s.rbuf`.

## `s:write(str[, timeout])`

Надстройка над методом `s:syswrite`.
Осуществляет запись до тех пор, пока:

* не будут записаны все данные
* не будет достигнут таймаут
* не произойдет ошибка

Возвращает `true` или `false` в случае успеха или ошибки.


## `s:recv(size[, flags])` и `s:send(str[, flags])`

Позволяет отправлять и принимать датаграммы с использованием системных вызовов `man 3 recv` и `man 3 send`.
Метод `s:send` возвращает `true` или `false` в случае успеха или ошибки.
Метод `s:recv` возвращает полученные данные в случае успеха и `nil` в случае ошибки.

# Примеры

## tcp-коннектор


```lua

function tcp_connect(host, port)
	local ainfo =
		 box.socket.getaddrinfo(host, port, nil, { protocol = 'tcp' })
	if ainfo == nil then
		error( box.errno.strerror(box.errno()) )
	end
	for i, a in pairs(ainfo) do
		local s = box.socket(a.family, a.type, a.protocol)
		if s == nil then
			error( box.errno.strerror(box.errno()) )
		end

		s:nonblock(true)

		if s:sysconnect(a.host, a.port) then
			return s
		end
	end

	error("Can't connect to " .. host .. ":" .. port)
end


```

## Клиент HTTP

```lua

function http_request(host, port, request)
    local s = tcp_connect(host, port)
    s:write(request)
    local header = s:readline(4096, { "\r\n\r\n", "\n\n" })
    header = parse_header(header)
    local body = s:read(header['content-length'])
    return body, header
end

```

## Echo-server

```lua

local ms = box.socket('PF_INET', 'SOCK_STREAM', 'tcp')
ms:nonblock(true)
ms:bind('127.0.0.1', 8080)
ms:listen(128)
while ms:readable() do
  local client = ms:accept()
  client:nonblock(true)
  box.fiber.wrap(
    function(client)
      local request = client:readline(512, { "\n" })
      client:shutdown('READ')
      client:write(request)
      client:close()
    end,
    client)
end

ms:close()

```

## tcp коннектор

На базе вышеприведенных функций написана функция `box.socket.tcp_connect`.

```lua

local socket = box.socket.tcp_connect(host, port, timeout)

```

Функция выполняет DNS преобразование переданных `host`, `port` и устанавливает соединение.
Так же как и в других случаях, если `host` содержит строку `unix/`, то `port` должен содержать путь к UNIX-сокету.