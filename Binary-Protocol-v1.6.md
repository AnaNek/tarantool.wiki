# This is a draft specification and it is now obsolete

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

MsgPack fixint only supports values in range [0..127]. All available
fixint key codes are defined by the specification (see below). 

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
* `0x1` **AUTH** - invoke an authentication plugin method
* `0x2` **SELECT** - select tuples
* `0x3` **INSERT** - insert tuples only if tuples with same keys do not exist
* `0x4` **REPLACE** - find tuples with the same key and replace they
* `0x5` **MERGE** - insert or replace tuples
* `0x6` **UPDATE** - update tuples
* `0x7` **DELETE** - delete tuple
* `0x8` **CALL** - call a Lua procedure by its name
* `0x9` **SUBSCRIBE** - replica subscription to updates 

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

### AUTH

* `0x10` **mech** -  MsgPack string
* `0x11` **args**  - MsgPack

### SELECT

* `0x1` - **space**
* `0x2` - **index**
* `0x23` **iterator**: MsgPack uint 8 - an [iterator type](http://www.tarantool.org/tarantool_user_guide.html#sp-box-index) for select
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
* `0x24` **limit** - MsgPack uint 32 
* `0x25` **offset** - MsgPack uint 32
* `0x26` **keys** - MsgPack array

### INSERT, REPLACE, REPLACE_IF_EXISTS

* `0x1` **space**
* `0x3` **tuple**

### DELETE

* `0x1` - **space**
* `0x2` - **index**
* `0x3` - **key**

### UPDATE 

* `0x1` - **space**
* `0x2` - **index**
* `0x3` - **key*
* `0x60` - **oplist**

where oplist ``[ [ op: uint, args: any...] ]``

Available operations:

 * `0x0` **UPDATE_OP_SET**
  - op = `0x0`: MsgPack uint: 8
  - docpath: MsgPack uint : 32 (field_id) | MsgPack string (JSON-path)
  - value: MsgPack any 
 * `0x1` **UPDATE_OP_ADD**
  - op = `0x1`: MsgPack uint: 8
  - docpath: MsgPack uint : 32 (field_id) | MsgPack string (JSON-path)
  - value: MsgPack uint | MsgPack int | MsgPack float | MsgPack double
 * `0x2` **UPDATE_OP_AND**
  - op = `0x2`: MsgPack uint: 8
  - docpath: MsgPack uint (field_id) | MsgPack string (JSON-path)
  - value: MsgPack uint | MsgPack int
 * `0x3` **UPDATE_OP_XOR**
  - op = `0x3`: MsgPack uint : 8
  - docpath: MsgPack uint : 32 (field_id) | MsgPack string (JSON-path)
  - value: MsgPack uint | MsgPack int 
 * `0x4` **UPDATE_OP_OR**
  - op = `0x4`: MsgPack uint : 8
  - docpath: MsgPack uint : 32 (field_id) | MsgPack string (JSON-path)
  - value: MsgPack uint | MsgPack int
 * `0x5` **UPDATE_OP_SUBSTRING** (was **UPDATE_OP_SPLICE**)
  - op = `0x5`: MsgPack uint : 8
  - docpath: MsgPack uint : 32 (field_id) | MsgPack string (JSON-path)
  - offset
  - cut_length
  - paste
 * `0x6` **UPDATE_OP_DELETE**
  - op = `0x6`: MsgPack uint : 8
  - docpath: MsgPack uint : 32 (field_id) | MsgPack string (JSON-path)
  - count: MsgPack uint
 * `0x7` **UPDATE_OP_INSERT**
  - op = `0x7`: MsgPack uint : 8
  - docpath: MsgPack uint : 32 (field_id) | MsgPack string (JSON-path)
  - value: MsgPack any

JSON-path is not supported by 1.6.0

### CALL

* **procname**
* **args**
* **offset** = 0
* **limit** = UINT32_MAX

## Key codes
Default values provided after = sign.

* `20` **procname**: MsgPack string - a procedure name for CALL
* `25` **exprlist** `[ [ op: uint, args: any...] ]` - an update expression for CALL
* `30` **keys** `[ [ key_part: any ] ]` - keys for select, update, delete
* `35` **tuples** `[ [ field: any ] ]` - tuples for insert, replace

Each request && response is defined as a list of available pairs.

## Responses

* **header**
  * **len**: uint32be - full request length without the header
  * **request_type**: uint32be - same values as for requests
* **body**: MsgPack Map `{key: MsgPack positive fixint, value: MsgPack}` - a key/value map that depends on **request_type**

* **sync** 
* **tuples** 

A feature request from D. Isaikin / MRU.
Dima wants to select individual parts of tuples instead in SELECT request.
It is equivalent to applying tuple_transform / tuple_update operation to the output result.
**exprlist** pair is needed for SELECT to implement that.

## Allow 1-byte fixstr for map keys -> discussion

Some programming languages (e.g. Perl) do not support numbers as Map keys.
As alternative we can allow user to send 1-char strings with key code instead of 
fixint.
