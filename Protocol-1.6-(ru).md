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
1. keys `[[ key_part ]]` - ключи для select, update, delete
1. tuples - для insert, replace
1. oplist `[[op, args...]]` - для update
1. (extension) `client_id`

Запросы
-------
