## Введение

Для того чтобы запускать Tarantool на различных архитектурах в
дереве исходников, в `extra/dist` есть скрипт `dist.lua`,
который можно вызывать из `init` используемой системы.

На системах `debian` и `redhat` при установке пакета мы
переименовали этот скрипт в `tarantoolctl` и положили в `/usr/bin'.

## Работа с instances

Данный скрипт предназначен для управления одним приложением Tarantool. Скрипт
берет на себя такие вещи как:

* Запуск
* Останов
* Rotation логов
* Вход в консоль к запущенному экземпляру
* Проверка статуса запущенности инстанса

### Параметры командной строки

```

dist.lua COMMAND instance_name


```

При запуске скрипт первично читает файл `/etc/default/tarantool` или
`/etc/sysconfig/tarantool` для получения информации о дефолтных настройках
в текущей операционной системе.

Пример файла `/etc/default/tarantool`:

```lua


-- Options for Tarantool
default_cfg = {
    -- will become pid_file .. instance .. '.pid'
    pid_file    =   "/var/run/tarantool",
    
    -- will become wal_dir/instance/
    wal_dir     =   "/var/lib/tarantool",
    
    -- snap_dir/instance/
    snap_dir    =   "/var/lib/tarantool",

    -- sophia_dir/instance/sophia
    sophia_dir    =   "/var/lib/tarantool",    

    -- logger/instance .. '.log'
    logger      =   "/var/log/tarantool",
    
    username    =   "tarantool",
}

instance_dir = "/etc/tarantool/instances.enabled"

-- vim: set ft=lua :

```

В данном скрипте определяется положение:

* Каталога с pid-файлами (и управляющими сокетами): `pid_file`;
* Каталога, где тарантул будет хранить xlog'и (`wal_dir`),
снапшоты (`snap_dir`) и репозиторий sophia (`sophia_dir`);
* Каталог, где будут храниться логи приложения
* Имя пользователя от имени которого запускать сервер

Так же дополнительно в этом же скрипте определено имя директории, которая
хранит в себе все приложения для данного хоста.

Таким образом, если пользователь хочет встроить свое приложение
в инфраструктуру тарантула (и дистрибутива) он должен сделать следующее:

1. положить свое приложение (например `my_app.lua`) или симлинк в каталог
`instance_dir`
2. Далее он может запустить, остановить, свое приложение, а так же ротировать
логи приложения, используя команду

```lua

	dist.lua start my_app
	dist.lua stop my_app
	dist.lua logrotate my_app
```

Так же пользователь сможет зайти в админскую консоль своего
приложения, используя команду

```lua

	dist.lua enter my_app

```

И проверить запущено ли приложение из своего скрипта:

```lua

       if dist.lua status my_app; then
             ...
       fi

```


## Запуск при `boot`

Может выглядеть как простейший скрипт, который обойдет все `lua` файлы
в каталоге `instance_dir` и для каждого из них вызовет команду:

```

	dist.lua start `basename $file .lua`

```

## Ротейт логов

Для системы `logrotate` конфиг файл может выглядеть так:

```

/path/to/tarantool/*.log {
    daily
    size 512k
    missingok
    rotate 10
    compress
    delaycompress
    create 0640 tarantool adm
    postrotate
        /path/to/dist.lua logrotate `basename $1 .log`
    endscript
}

```