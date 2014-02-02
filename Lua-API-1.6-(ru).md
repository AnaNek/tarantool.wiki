## Передача параметров

roman: Var args (...) больше не используется.  После введения MessagePack tuple и key будут эквивалентны lua table как array (`tuple === key === {field1, field2, field3, ...}`). Соответственно, все функции, которые могут принимать tuple, должны принимать и lua table (array) и наоборот.

При передаче одного скаляра вместо таблицы в качесте параметра, упаковщик автоматически будет паковать его как массив из одного элемента. То есть `box.tuple.new(5) = box.tuple.new({5})`, `box.select(5) == box.select({5})`. 

Здесь и далее:

- `key = tuple = scalar | struct of elems`
- `scalar = nil | number | boolean | string | boolean | cdata (u)int(8|16|32|64)_t`
- `struct` = table as array | table as map | tuple (=== table as array)`
- `elem =  scalar | struct`


## iterator

Возвращает итератор.

```lua

box.space.name.index.iname:iterator(key, opts)

```

Опции итератора:

1. `type` - тип итератора (если не передан - `box.index.EQ`), можно задавать строкой `EQ`, `ALL`, `GE` итп
1. `limit` - ограничение на число итераций
1. `offset` - начальное смещение итератора
1. `grep` - функция для фильтрации значений

## min, max, count

```lua

box.space.name.index.iname:min(key, opts)
box.space.name.index.iname:max(key, opts)
box.space.name.index.iname:count(key, opts)

```

возвращает минимум, максимум, количество записей, соответствующих ключу. 
Опции:

1. `grep` - функция для фильтрации значений

## select

1. удаляем все select'ы: `select_limit`, `select_*_range` как методы `space`
1. у space остается только один `select`, который не принимает отныне номер ключа, а всегда адресуется к primary key
1. у индекса тоже остается только один `select`

```lua

-- Селект как свойство space:
box.space.name:select(key)
box.space.name:select(key, { option = value })

-- Селект как свойство индекса
box.space.name.index.iname:select(key)
box.space.name.index.iname:select(key, { option = value })

```

Основные замечания:

1. `select` как метод спейса всегда адресует к Primary key
1. **важно**: если не указан `limit` в опциях к `select`, то считается что запрашивается строго один `tuple` и в случае если в БД есть более одного `tuple`, то такой `select` генерирует исключение

### Опции `select`

* `limit` - ограничение на количество записей для выборки. Если опция опущена, либо указан `nil`, то это эквивалентно тому, что пользователь запрашивает один `tuple`, но при этом `tuple` (в отличие от `limit = 1`) возвращается как скаляр, а не как список таплов
* `offset` - смещение в выборке. Имеет смысл только в случае если опция `limit` тоже указана
* `iterator` - вариант итератора, применяемого для выборки из БД. по умолчанию: `EQ`, возможные варианты те же что и в прочих итераторах у нас: `GT`, `GE`, `REQ`, `LT` итп
* ~~`grep` - функция для фильтрации выборки. Сюда может передаваться как ссылка на функцию (Lua-запрос), так и ее имя (iproto-запрос). Функция принимает на вход выбранный таппл, возвращает `true` для того чтобы таппл фигурировал в выборке, `false` для того чтобы тапл был исключен из выборки, и `nil` для того чтобы закончить выборку~~
* ~~`map` - функция (или имя функции) для трансформации выборки. Если указана опция `grep`, то обрабатывается после нее. На входе принимает таппл, на выходе возвращает модифицированный таппл (или lua таблицу).~~

roman: `grep` и `map` **отложить для обсуждения**

roman: в какой таблице будет enum c EQ, GE, и т.п. Или лучше сделать строкой?

## `delete`

```lua

-- Методы space
box.space.name:delete(key)
box.space.name:delete(key, { option = value })

-- Методы индексов
box.space.name.index.iname:delete(key)
box.space.name.index.iname:delete(key, {option = value})

```

Функция-метод space точно так же как и для `select` переадресует запрос первичному ключу.
Функция-метод для индекса - удаляет тапл из БД.

### Опции `delete`

пока нет. возможно когда впилим удаление по частичному ключу они появятся

## `insert`, `replace`, `store`

Оба метода имеют одну и ту же семантику.

```lua

box.space.name:insert(tuple)
box.space.name:insert(tuple, { option = value })

```

### Опции `insert`, `replace`, `store`

* `old = true|false` - вернуть старый (замененный) тапл. По умолчанию имеет значение `false`

roman: Предлагаю разрешить путаницу с флажками `BOX_ADD` и BOX_REPLACE`
Семантика `insert`, `replace`, `store` должна быть следующей:

- `insert` - вставляет запись только если такой нет в space, иначе TUPLE_EXISTS exception (= флаг `BOX_ADD`)
- `replace` - заменяет существующий tuple в space, если не существует - TUPLE_NOT_EXISTS exception (= флаг `BOX_REPLACE`)
- `store` - вставляет или заменяет запись

Несовместимые изменения: в 1.5 `replace` работал как `store`.
Предлагаю распространить именования на все коннекторы.

roman: `old` или все же `return_tuple`?

## `update`

Метод space'а так же перевызывает метод `update` у первичного индекса, как и для случаев `select` и `delete`

```lua

-- Методы space
box.space.name:update(key, oplist)
box.space.name:update(key, oplist, options)


-- Методы индекса
box.space.name.index.iname:update(key, oplist)
box.space.name.index.iname:update(key, oplist, options)

```

### операции (`oplist`)

Представляют собой массив операций, каждая из операций - lua-табличка состоящая из двух и более полей:

```lua
{
  { 'del', 3 },                       -- удалить третий корневой элемент
  { 'del', 3, 4 },                    -- удалить 4 элемента начиная с третьего корневого элемента
  { 'set', 5, { 'abc', 'cde' } },     -- присвоить 5-му корневому элементу массив {'abc', 'cde'}
}
```

Таким образом каждая операция содержит следующие элементы:

1. имя операции
1. адрес элемента: если это число - значит это номер корневого элемента тапла, если это строка - это значит это JSONpath адресующий произвольный элемент в тапле
1. опциональные параметры операции

roman: предлагаю все же enum вместо строчек, дабы не парсить это всё в луашке, а сразу паковать oplist в MsgPack и отдавать в `tuple_update`.

#### Предварительный список операций

1. `set(addr, value)` - присвоение значения полю
1. `del(addr[, count])` - удаление поля
1. `ins(addr, value)` - вставка поля перед указанным
1. `substr(addr, index, len, newstr)` - модификация поля а-ля `perldoc substr`
1. `add(addr, value)`, `or(addr, value)`, `xor(addr, value)`, `sub(addr, value)`, `and(addr, value)` - арифметические и логические операции
1. `append([addr, ] value)` - дописать в хвост массива элемент (если адрес не указан - дописывает в хвост корневому массиву)

### Опции update

* `old = true|false` - вернуть новый или старый тапл. по умолчанию - `false`

## TODO

 * Индексация тапла с нуля или единицы (`tuple.new({1, 2, 3, {'a', 'b', 'c'}})[3][1]`)
 * Возвращать nil или выкидывать exception если поля нет в тапле (i > arity)



