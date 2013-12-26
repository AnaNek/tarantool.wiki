# Definitions

* **server** - Tarantool
* **client** -  a client program that connects to the server (can be another Tarantool)
* **MsgPack** - a [binary serialization format](/msgpack/msgpack/blob/master/spec.md)
* **MsgPack Type** - a MsgPack data type as defined in MsgPack spec
* **uint32be** - 32-bit unsigned integer big-endian 

# Request Structure

Protocol is fully asynchronous - responses can arrive out of order.

Order of `{key, value}` pairs is not important. If implementation does no support some key for given request_type the server must ignore it.

MsgPack fixint only supports [0..127] values. All available key codes are defined by the specification (see below). 

The top-level structure of the request is:

* **len**: uint32be - length of the request header
* **header** - MsgPack map with fields common to all or most requests
* [**body**] - optional, the exact format is defined by the header

Header
------

Header is a message pack map {key: MsgPack positive fixint, value: MsgPack} which may contain 
the following members:

* **len** - mandatory - MsgPack uint 32, body length, key code 0
* **type** - mandatory - MsgPack uint 32, request type, key code 1,
* **sync** - mandatory - MsgPack uint 32 - a sequence number chosen by client to match responses with requests (needed to make the protocol asynchronous), key code 2
* **shard id** - optional, a hint 

**request_type** is one of:
* `0x0` **SELECT** - select tuples
* `0x1` **INSERT** - insert tuples only if tuples with same keys do not exist
* `0x2` **REPLACE** - find tuples with the same key and replace they
* `0x3` **STORE** - insert or replace tuples
* `0x4` **UPDATE** - update tuples
* `0x5` **DELETE** - delete tuple
* `0x6` **CALL** - call a Lua procedure by its name
* `0x7` **AUTH** - invoke an authentication plugin method

Body
----
MsgPack, the content depends on request type


## Key codes

The types codes are numbered continuously for both requests and responses.

* `0` 
* `5` **shard_id**: MsgPack uint: 32 - a hint from client 
* `10` **space**: MsgPack uint: 32 - space identifier
* `11` **index**: MsgPack uint: 32 - index identifier
* `12` **offset**: MsgPack uint: 32 - specifies how many tuples to skip before returning result
* `13` **limit**: MsgPack uint: 32 - a maximum number of affected rows (how many tuples to return/update/delete)
* `14` **iterator**: MsgPack uint: 8 - an [iterator type](http://www.tarantool.org/tarantool_user_guide.html#sp-box-index) for select
    - 0x0 **ALL**
    - 0x1 **EQ**
    - 0x2 **GT**
    - 0x3 **REQ**
    - 0x4 **GE**
    - 0x5 **LT**
    - 0x6 **LE**
    - 0x7 **BITS_ALL_SET**
    - 0x8 **BITS_ANY_SET**
    - 0x9 **BITS_ALL_NOT_SET**
* `20` **procname**: MsgPack string - a procedure name for CALL
* `25` **exprlist** `[ [ op: uint, args: any...] ]` - an update expression for CALL
* `30` **keys** `[ [ key_part: any ] ]` - keys for select, update, delete
* `35` **tuples** `[ [ field: any ] ]` - tuples for insert, replace

Each request && response is defined as a list of available pairs.

## Requests

Default values provided after = sign.

### Common fields

* **shard_id**
* **sync** 

### SELECT

* **space**
* **index** = 0
* **limit** = UINT32_MAX
* **offset** = 0
* **iterator** = EQ
* **keys**

### STORE, INSERT, REPLACE

* **space**
* **tuples** - only one tuple is supported by 1.6.0 (need transactions for more)
* **offset** = 0
* **limit** = UINT32_MAX

### DELETE

* **space**
* **index** = 0
* **keys** - only one key is supported by 1.6.0 (need transactions for more)
* **offset** = 0
* **limit** = UINT32_MAX

### UPDATE 

* **space**
* **index** = 0
* **keys** - only one key is supported by 1.6.0 (need transactions for more)
* **limit** = UINT32_MAX
* **offset** = 0 
* **oplist**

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

## Responses

* **header**
  * **request_type**: uint32be - same values as for requests
  * **len**: uint32be - full request length without the header
* **body**: MsgPack Map `{key: MsgPack positive fixint, value: MsgPack}` - a key/value map that depends on **request_type**

### Common fields

* **sync** 
* **tuples** 

No specific fields are defined for existing request ids.

# Pros and Cons

Pros:

* Good forward and backward compatibility
* Easy to decode
* Easy to encode

Cons:

* Decode can be a little bit slow than current implementation (not more than 2-3%)

# Proposed Changes

## Optimization #1 -> discarded

Split **data** to **meta** and **data**

* **meta_size**: uint32
* **meta**: MsgPack Map as defined above
* **data_size**: uint32
* **data**: MsgPack Array - to store ``keys``, ``tuples``

Reason: keys and tuples can be very huge

## Optimization #2 -> discarded

Same as #1, but use MsgPack map for `data`.

Reason: more flexible

## Tuple Transform for Select -> discussion

A feature request from D. Isaikin / MRU.
Dima wants to select individual parts of tuples instead in SELECT request.
It is equivalent to applying tuple_transform / tuple_update operation to the output result.
**exprlist** pair is needed for SELECT to implement that.

## Allow 1-byte fixstr for map keys -> discussion

Some programming languages (e.g. Perl) do not support numbers as Map keys.
As alternative we can allow user to send 1-char strings with key code instead of 
fixint.
 
# TODO/Questions

<a name="todo"></a>
* Change header
* Properly define UPDATE operations
