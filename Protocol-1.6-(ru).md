Структура запроса:

* iproto header
  * type
  * len
  * request_id
* MsgPack Map хранит map с ключами 0..127 и произвольными значениями. Набор пар определяется в зависимости от запроса.

Номера ключей:

1. space
1. index
1. limit
1. offset
1. procname
1. keys `[ [ key_part ] ]` - ключи для select, update, delete
1. tuples - для insert, replace
1. oplist `[ [ op, args...] ]` - для update
1. (extension) `client_id`
1. return_tuple: boolean - для insert, update, delete
1. add: boolean - для insert 
1. replace: boolean - для insert 
1. args - для call

# Запросы

## Select

Содержит пары space, index (opt), limit (opt), offset (opt), keys

## Insert

Содержит пары space, tuples, return_tuple, add, replace  

## Delete

Содержит пары space, index (opt), limit (opt), offset (opt), keys, return_tuple

## Update 

Содержит пары space, index (opt), limit (opt), offset (opt), keys, oplist, return_tuple

## Call

Содержит пары procname, args, return_tuple, 

Pros:

* **Абсолютно расширяемый протокол**
* Сохранение обратной совместимости со старыми клиентами при расширении
* Удобство написания клиентов

Cons:

* Возможно чуть более медленный парсинг
* Необходимость хранения распарсенной версии запроса (сейчас всё равно также)

Protocol 1.6 v2
===============

Данный вариант отличается от предыдущего тем, что `keys` и `tuple` переносятся в хвост. По сути дела есть две части запроса - meta и данные, причем изначально подразумевается что sizeof(meta) >> sizeof(data) (размер меты намного больше чем данных).

* iproto header
  * type
  * len
  * request_id
* meta_size: uint32
* meta: MsgPack Map хранит map с ключами 0..127 и произвольными значениями. Набор пар определяется в зависимости от запроса (см. выше)
* data_size: uint32
* data: MsgPack Array - для хранения  ``keys``, ``tuple``.

Protocol 1.6 v3
===============

Тоже самое что v2, только вместо data: MsgPack Array читать как data: MsgPack Map и определить отдельный список ключей для data.

