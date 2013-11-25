# Definitions

* **server** - Tarantool
* **client** -  a client program that connects to the server (can be another Tarantool)
* **uint32le** - 32-bit unsigned integer little-endian 
* **MsgPack** - a [https://github.com/msgpack/msgpack/blob/master/spec.md](binary serialization format)
* **MsgPack Type** - a MsgPack data type as defined in MsgPack spec

# Request Structure

Protocol is fully asynchronous - responses can arrive out of order.

* **header** (cannot be changed due to MRU requirements)
  * **request_type**: uint32le
    - `0x20` **SELECT** - select tuples
    - `0x21` **INSERT** - insert tuples only if tuples with same keys do not exist
    - `0x22` **REPLACE** - find tuples with the same key and replace they
    - `0x23` **STORE** - insert or replace tuples
    - `0x24` **UPDATE** - update tuples
    - `0x25` **DELETE** - delete tuple
    - `0x26` **CALL** - call a Lua procedure by its name
    - `0x27` **EXEC** - execute raw Lua command
  * **len**: uint32le - full request length without header
  * **request_id**: uint32le - a sequence number chosen by client to match responses with requests (needed to make the protocol asynchronous)
* **body**: MsgPack Map `{key: MsgPack positive fixint, value: MsgPack}` - a key/value map that depends on **request_type**

Order of `{key, value}` pairs is not important. If implementation does no support some key for given request_type the server must ignore it.

MsgPack fixint only supports [0..127] values. All available key codes are defined by the specification (see below). 

# Requests

Each request is defined as a list of available pairs. The types codes are numbered continuously (see below).

## SELECT

Contains pairs:

* space
* index = 0
* limit = 1
* offset = 0
* iterator = EQ
* keys

## STORE

Contains pairs: 

* space
* tuples
* return_tuple
* add
* replace  

## DELETE

Contains pairs:

* space
* index (opt)
* limit (opt)
* offset (opt)
* keys
* return_tuple

## UPDATE 

Contains pairs:

* space
* index (opt)
* limit (opt)
* offset (opt)
* keys
* oplist
* return_tuple

## CALL

Contains pairs:

* procname
* args
* return_tuple, 

## EXEC

* procname - used as an expression

# Available Key Codes

1. space: MsgPack uint
1. index: MsgPack uint
1. limit: MsgPack uint
1. offset: MsgPack uint
1. iterator: MsgPack uint - an [iterator type](http://www.tarantool.org/tarantool_user_guide.html#sp-box-index) for select
    - 0x0 ALL
    - 0x1 EQ
    - 0x2 GT
    - 0x3 REQ
    - 0x4 GE
    - 0x5 LT
    - 0x6 LE
    - 0x7 BITS_ALL_SET
    - 0x8 BITS_ANY_SET
    - 0x9 BITS_ALL_NOT_SET
1. procname: MsgPack string
1. keys `[ [ key_part: any ] ]` - keys for  select, update, delete
1. tuples `[ [ key_part: any ] ]` - for insert, replace
1. oplist `[ [ op: uint, args: any...] ]` - for update
1. return_tuple: MsgPack boolean - для insert, update, delete
1. add: MsgPack boolean - for insert 
1. replace: MsgPack boolean - for insert 
1. args: MsgPack any - for call

## Pros and Cons

Pros:

* Good forward and backward compatibility
* Easy to decode
* Easy to encode

Cons:

* Decode can be a little bit slow than current implementation (not more than 2-3%)
