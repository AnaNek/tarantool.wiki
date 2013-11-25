# Definitions

* server - Tarantool
* client -  a client program that connected to the server (can be another Tarantool)
* uint32le - 32-bit unsigned integer little-endian 
* MsgPack - a [https://github.com/msgpack/msgpack/blob/master/spec.md](binary serialization format)
* MsgPack Type - a MsgPack data type as defined in MsgPack spec

# Request Structure

Protocol is fully asynchronous - responses can arrive out of order.

* header (cannot be changed due to MRU requirements)
  * request_type: uint32le
    - 0x20 SELECT - select tuples
    - 0x21 STORE - insert/replace/store tuples
    - 0x22 UPDATE - update tuples
    - 0x23 DELETE - delete tuple
    - 0x24 CALL - call a Lua procedure by its name
    - 0x25 EXEC - execute raw Lua command
  * len: uint32le - full request length without header
  * request_id: uint32le - a sequence number chosen by client to match responses with requests (needed to make the protocol asynchronous)
* body: MsgPack Map {key: MsgPack positive fixint, value: MsgPack} - a key/value map that depends on request_type

Order of {key, value} pairs is not important. If implementation does no support some key for given request_type the server must ignore it.

MsgPack fixint only supports [0..127] values. All available key codes are defined by the specification (see below). 

# Requests

All requests are defined as the list of available pairs.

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

# Reference

## Available Key Codes

1. space: uint
1. index: uint
1. limit: uint
1. offset: uint
1. procname: string
1. keys `[ [ key_part: any ] ]` - keys for  select, update, delete
1. tuples `[ [ key_part: any ] ]` - for insert, replace
1. oplist `[ [ op: uint, args: any...] ]` - for update
1. return_tuple: boolean - для insert, update, delete
1. add: boolean - для insert 
1. replace: boolean - для insert 
1. args: any - для call

## Pros and Cons

Pros:

* Good forward and backward compatibility
* Easy to decode
* Easy to encode

Cons:

* Decode can be a little bit slow than current implementation (not more than 2-3%)
