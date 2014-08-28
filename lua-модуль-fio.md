Для работы с файловой системы из тарантула в него включен модуль `fio`

```lua

local fio = require 'fio'

local fh = fio.open(path, 'O_RDONLY')
local data = fh:read(1024)
fh:close()

```

Все операции выполняются асинхронно.
API практически полностю соответствует семантике POSIX/syscalls:

## Общие функции

### Работа с именами файлов

#### pathjoin

```lua

local path = fio.pathjoin('/etc', 'default', 'myfile')

```

Собирает путь к файлу из частей.

#### basename

```lua

local name = fio.basename('/path/to/my.lua', '.lua')

```

Выделяет из пути базовое имя точки и удаляет из нее
суффикс (если таковой передан).

### Работа с файловой системой

#### umask

````lua

umask(tonumber('755', 8))


```

Изменяет дефолтные права текущего процесса.
Подробности см в `man 2 umask`

#### lstat, stat

```lua

local stat = fio.lstat('/path/to/file')

```

Возвращает информацию о файловом объекте. Возвращается в виде таблицы
с полями: `dev`, `inode`, `mode`, `nlink`, `uid`, `gid`, `rdev`, `size`,
`blksize`, `blocks`, `ctime`, `mtime`, `atime`.

Подробнее см `man 2 lstat` и `man 2 stat`.

#### `mkdir`, `rmdir`

```lua

	if fio.mkdir('/path/to/dir', tonumber('0755', 8)) then
		...
	else
		error(errno.strerror())
	end


	if fio.rmdir('/path/to/dir') then
		...
	else
		error(errno.strerror())
	end
```

Создание или удаление директории. Функции возвращают `true` или `false` в
зависимости от успешности.

Подробнее смотри в `man 2 mkdir`, `man 2 rmdir`.

#### `glob`

```lua

	local list = fio.glob('/etc/*')

```

Читает список файлов из директории по маске. Подробнее см. в `man 3 glob`.
Список строится с единственным флагом, управляющим поведением функции:
`GLOB_NOESCAPE`.

Возвращает список файлов или `nil` в случае неудачи.

#### link, symlink, readlink, unlink

Функции для работы с файловыми ссылками.

```lua

	if fio.link('file1', 'newpath') then
		...
	end

	fio.symlink('file1', 'newpath2')

	local object = fio.readlink('file1')

	fio.unlink('file1')
```

Функции создания и удаления ссылок возвращают `true`, `false` в
зависимости от успеха.
`readlink` возвращает прочитанную ссылку или `nil` в случае неудачи.

Подробнее см. в `man 2 readlink`, `man 2 link`, `man 2 symlink`, `man 2 unlink`.


#### rename

Функция переименования объекта в файловой системе.

```lua

	if fio.rename('file1', 'newname') then
		...
	end
```

Подробнее см. `man 2 rename`. Возвращает `true` или `false` в зависимости
от успешности операции.

#### chown, chmod

Управление правами на файловые объекты, а так же изменение владельца объекта.
Возвращают `true` или `false` в зависимости от успеха.
Подробнее смотри в `man 2 chown` и `man 2 chmod`.

Важно: `chown` в качестве аргумента может принимать как числа (`uid`, `gid`),
так и названия групп или имена пользователей. Например:

```lua

	fio.chmod(path, tonumber('0755', 8))

	fio.chown(path, 'root', 'admin')
```

#### truncate

Обрезание файла до заданной величины.

```lua

	fio.truncate(path, size)
```

Возвращает `true`, `false` в зависимости от успешности.
Подробнее см. в `man 2 truncate`.

#### sync

Синхронизация дисковых изменений. Подробнее см. `man 2 sync`.

```lua

	fio.sync()

```

### Работа с файлами

Файл открывается при помощи функции `open`.

```lua

	local fh = fio.open(path, flags, mode)

```

Где `flags` - это флаги с которыми нужно открыть файл. Это могут быть
как непосредственно переданное число, так и один или несколько текстовых
констант: `O_RDONLY`, `O_WRONLY`, `O_RDWR` и так далее.

Если нужно указать более одного флага - они объединяются в таблицу:

```lua

	local fh = fio.open(path, { 'O_RDWR', 'O_APPEND' })

```

Функция возвращает файловый объект, либо `nil` в случае ошибки.

### Методы файлового объекта


