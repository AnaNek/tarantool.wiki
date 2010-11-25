# Supported protocols

## Memcached

Given memcached=1 in the configuration file the behavior of '**tarantool_silverbox**' is similiar to that of the memcached. Command processing occurs on the primary_port, as indicated in the configuration file

* [[Information about the protocol on the developer’s site|http://code.sixapart.com/svn/memcached/trunk/server/doc/protocol.txt]]
* [[Information about the protocol from code.google.com|http://code.google.com/p/memcached/wiki/NewCommands]]

## IPROTO

A binary protocol, extending the possibilities for utilizing the server

### Basic format
* Query: `<header: <msg, len, sync> ><data>`
    * `<msg: uint32_t>`: The code of the operation which the server must execute
    * `<len: uint32_t>`: The length of the data packet which does not count the header size
    * `<sync: uint32_t>`: A random number which identifies the query
    * `<data: uint8_t[]>`: User data of arbitrary size
* Answer: `<header><ret_code>[<data>]`
    * `<header: <msg, len, sync>': same format as in query
    * `<ret_code: uint32_t>`: Return code
    * `<data: uint8_t[]>`: If the command returns data, it will be included after the return code.

Msg code `0xff00` is special: it' a ping command. Upon recieving it from network server replies with same message code.

### Return codes

Information about errors is reported in two parts. The three higher bytes give the error number, while the lower byte gives the error type.

Error types:

* 00: The query executed successfully. If the command returns data (e.g., Select), it is included after the return code, and 0x00 will be in the lower byte
 * 01: A temporary error, meaning that the query should be reissued. Usually this occurs when two clients attempt to change the same data simultaneously.
 * 02: The query cannot be executed


Return codes:

 * `ERR_CODE_OK,                    0x00000000`:  The query was executed without errors
 * `ERR_CODE_NONMASTER,             0x00000102`: An attempt was made to change data on a read-only port.
 * `ERR_CODE_ILLEGAL_PARAMS,        0x00000202`: Incorrectly formatted query
 * `ERR_CODE_NODE_IS_RO,            0x00000401`: The requested data is blocked from modification
 * `ERR_CODE_NODE_IS_LOCKED,        0x00000601`: The requested data is not available
 * `ERR_CODE_MEMORY_ISSUE,          0x00000701`: An error occurred when allocating memory
 * `ERR_CODE_UNSUPPORTED_COMMAND,   0x00000a02`: The query is not recognized
 * `ERR_CODE_WRONG_FIELD,           0x00001e02`: An unknown field was requested
 * `ERR_CODE_WRONG_NUMBER,          0x00001f02`: An out-of-range numeric value was included in the query
 * `ERR_CODE_DUPLICATE,             0x00002002`: An attempt was made to create an object with an existing key.
 * `ERR_CODE_NOTHING,               0x00002400`: The query does not support data modification or return
 * `ERR_CODE_WRONG_VERSION,         0x00002602`: The protocol version is not supported
 * `ERR_CODE_UNKNOWN_ERROR,         0x00002702`: Unknown error

## Silverbox

User data in the module is grouped in n-tuples. BER coding is used for saving the field lengths. The tuple length is fixed within a given table, and is determined in the configuration file.

terminology:

* `varint32`: int32_t BER. The number of bytes in the tuple, from 1 to 5 inclusive
* `field_t`: `<size, varint32><data, uint8_t[]>`, The field with the user data of indicated length
* `tuple_t`: `<field[1], field_t>...<field[n], field_t>`, The tuple with fields from the user data
* `key_t`: `<key_cardinality, int32_t><key_fields, tuple_t>`


Flags:

 * `BOX_RETURN_TUPLE: 0x01`: Whether or not it is required to return a tuple in answer to Insert or Update.

### Commands

* Insert (`msg = 13`)
  * Query:
    * `<n, uint32_t>`: Namespace number
    * `<flags, uint32_t>`
    * `<cardinality, uint32_t>`: Number of fields in the tuple
    * `<field[0], field_t>`
    * ...
    * `<field[cardinality-1], field_t>`
   * Answer:
     * `<ret_code, uint32_t>`
     * `<tuples_affected, uint32_t>`: The number of modified tuples
     * **if** `flags & BOX_RETURN_TUPLE`
       * `<tuple_data_size, uint32_t>`
       * `<cardinality, uint32_t>`
       * `<tuple_data, tuple_t>

* Select (`msg = 17`)
  * Query:
    * `<n, uint32_t>`: Namespace number
    * `<index_n, uint32_t>`: Index number
    * `<offset, uint32_t>`: Offset of the return data
    * `<limit, uint32_t>`: Maximal number of results in the answer
    * `<count, uint32_t>`: Number of keys for the current query
    * `<key[0], key_t>`
    * ...
    * `<key[count-1], key_t>`
  * Answer:
    * `<ret_code, uint32_t>`
    * `<count, uint32_t>`: The number of tuples in the answer
    * `tuple[0]`:
      * `<tuple_data_size, uint32_t>`: Length of the data
      * `<cardinality, uint32_t>`: Count of fields
      * `<tuple_data, tuple_t>`: Tuple with data
    * ...
    * `tuple[count-1]`: ...

* Update fields (`msg = 19`)
  * Query:
    * `<n, uint32_t>`: Namespace number
    * `<flags, uint32_t>`
    * `<key, key_t>`: for now key cardinality of 1 is only allowed
    * `<op_cnt, uint32_t>`: number of operations to do
    * `op[0]`:
      * `<fieldno, uint32_t>`: number of the field to update
      * `<op, uint8_t>`: operation:
        * 0x00 - `set`
        * 0x01 - `add`
        * 0x02 - `and`
        * 0x03 - `xor`
        * 0x04 - `or`
      * `<argument, field_t>`: argument for the operation, limitations:
        * `set`- `uint8_t[]`
        * `add` - `int32_t`
        * `and`, `or`, `xor` - `uint32_t`
    * ...
    * `op[op_cnt-]`: ...
  * Answer:
    * `<ret_code, uint32_t>`: Return code
    * `<tuples_affected, uint32_t>`: The number of modified tuples
    * **if** `flags & BOX_RETURN_TUPLE`
      * `<tuple_data_size, uint32_t>`
      * `<cardinality, uint32_t>`
      * `<tuple_data, tuple_t>`

* Delete (`msg = 20`)
  * Query:
    * `<n, uint32_t>`: Namesapce number
    * `<key, key_t>`: for now key cardinality of 1 is only allowed
  * Answer:
    * `<ret_code, uint32_t>`
    * <tuples_deleted, uint32_t>: The number of deleted tuples
