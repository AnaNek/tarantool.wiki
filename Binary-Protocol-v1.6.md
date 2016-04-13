# Documentation moved to [site](http://tarantool.org/doc/dev_guide/box-protocol.html)

### This is a draft specification and it is now obsolete!

Please see https://github.com/tarantool/tarantool/blob/master/doc/box-protocol.txt

# Definitions

* **server** - Tarantool
* **client** -  a client program that connects to the server (can be another
  Tarantool)
* **MsgPack** - a [binary serialization
  format](/msgpack/msgpack/blob/master/spec.md)
* **MsgPack Type** - a MsgPack data type as defined in MsgPack spec
* **uint32be** - 32-bit unsigned integer big-endian 

# Request Structure

The protocol is fully asynchronous, responses can arrive out of order.

In a request, the order of `{key, value}` pairs is not important. If
the implementation does no support a key for a given request type
it ignores it.

MsgPack positive fixint only supports values in range [0..127]. 
All available fixint key codes are defined by the specification (see below). 

The top-level structure of the request is:

* **len**: uint32be - length of the request header
* **header** - MsgPack map with fields common to all or most requests
* [**body**] - optional, the exact format is defined by the header

Header
------

The header is a message pack map {key: MsgPack positive fixint, value:
MsgPack} which contains the following members:

* **len** - mandatory - MsgPack uint 32, body length, key code 0
* **type** - mandatory - MsgPack uint 32, request type, key code 1,
* **sync** - mandatory - MsgPack uint 32 - a sequence number chosen by
  client to match responses with requests (needed to make the protocol
  asynchronous), key code 2
* **shard id** - optional, a hint 

**request_type** is one of:
* `0x0` **PING** - check if the server is alive
* `0x1` **SELECT** - select tuples
* `0x2` **INSERT** - insert tuples only if tuples with same keys do not exist
* `0x3` **REPLACE** - find tuples with the same key and replace they
* `0x4` **UPDATE** - update tuples
* `0x5` **DELETE** - delete tuple
* `0x6` **CALL** - call a Lua procedure by its name

Body
----
MsgPack, the content depends on the request type.
Since requests have common attributes, they will be described
first.

* `0x0` **space**: MsgPack uint: 32 - space identifier
* `0x1` **index**: MsgPack uint: 32 - index identifier

## Requests

### PING

Ping request has no body.

### SELECT

* `0x10` - **space**
* `0x11` - **index**
* `0x12` **limit** - MsgPack uint 32 
* `0x13` **offset** - MsgPack uint 32
* `0x20` **key** - MsgPack array
* `0x14` **iterator**: MsgPack uint 8 - an [iterator type](http://www.tarantool.org/tarantool_user_guide.html#sp-box-index) for select
    - 0x0 **EQ**
    - 0x1 **GT**
    - 0x2 **REQ**
    - 0x3 **GE**
    - 0x4 **LT**
    - 0x5 **LE**
    - 0x6 **BITS_ALL_SET**
    - 0x7 **BITS_ANY_SET**
    - 0x8 **BITS_ALL_NOT_SET**
    - 0x9 **ALL**


### INSERT, REPLACE, REPLACE_IF_EXISTS

* `0x01` **space**
* `0x21` **tuple**

### DELETE

* `0x01` - **space**
* `0x02` - **index**
* `0x20` - **key**

### UPDATE 

* `0x01` - **space**
* `0x02` - **index**
* `0x20` - **key*
* `0x21` - **oplist**

where oplist ``[ [ op: string, args: any...] ]``

Available operations:

 * `=` **UPDATE_OP_SET**
    - docpath: MsgPack uint : 32 (field_id)
    - value: MsgPack any 
 * `+` **UPDATE_OP_ADD**
    - docpath: MsgPack uint : 32 (field_id) | MsgPack string (JSON-path)
    - value: MsgPack uint | MsgPack int | MsgPack float | MsgPack double
 * `&` **UPDATE_OP_AND**
    - docpath: MsgPack uint (field_id) | MsgPack string (JSON-path)
    -   value: MsgPack uint | MsgPack int
 * `^` **UPDATE_OP_XOR**
    - docpath: MsgPack uint : 32 (field_id) | MsgPack string (JSON-path)
    - value: MsgPack uint | MsgPack int 
 * `|` **UPDATE_OP_OR**
    - docpath: MsgPack uint : 32 (field_id) | MsgPack string (JSON-path)
    - value: MsgPack uint | MsgPack int
 * `:` **UPDATE_OP_SPLICE**
    - docpath: MsgPack uint : 32 (field_id) | MsgPack string (JSON-path)
    - offset
    - cut_length
    - paste
 * `#` **UPDATE_OP_DELETE**
  - docpath: MsgPack uint : 32 (field_id) | MsgPack string (JSON-path)
  - count: MsgPack uint
 * `!` **UPDATE_OP_INSERT**
  - docpath: MsgPack uint : 32 (field_id) | MsgPack string (JSON-path)
  - value: MsgPack any

JSON-path is not supported by 1.6.0

### CALL

* `0x22` - **procname**
* `0x21` - **args**

## Responses

* **header**
  * **len**: uint32be - full request length without the header - always comes as msgpack 5-byte format
  * **result code**: uint32be - 0 for success, or tarantool error code and flags

* **body**: MsgPack Map `{key: `0x30` - DATA, value: MsgPack array of tuples}`

