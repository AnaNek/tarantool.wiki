Request:

* iproto header
  * type
  * len
  * request_id
* body: MsgPack Map - contains {key, value} where key is [0..127] and values is arbitrary MsgPack element

Available keys:

1. space
1. index
1. limit
1. offset
1. procname
1. keys `[ [ key_part ] ]` - keys for  select, update, delete
1. tuples - for insert, replace
1. oplist `[ [ op, args...] ]` - for update
1. (extension) `client_id`
1. return_tuple: boolean - для insert, update, delete
1. add: boolean - для insert 
1. replace: boolean - для insert 
1. args - для call

# Requests

## Select

Contains pairs: space, index (opt), limit (opt), offset (opt), keys

## Insert

Contains pairs:  space, tuples, return_tuple, add, replace  

## Delete

Contains pairs:  space, index (opt), limit (opt), offset (opt), keys, return_tuple

## Update 

Contains pairs: space, index (opt), limit (opt), offset (opt), keys, oplist, return_tuple

## Call

Contains pairs:  procname, args, return_tuple, 

Pros:

* Good forward and backward compatibility
* Easy to decode
* Easy to encode

Cons:

* Decode can be a little bit slow than current implementation (not more than 2-3%)

Protocol 1.6 v2
===============

Данный вариант отличается от предыдущего тем, что `keys` и `tuple` переносятся в хвост. По сути дела есть две части запроса - meta и данные, причем изначально подразумевается что sizeof(meta) << sizeof(data) (размер меты намного больше чем данных).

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
