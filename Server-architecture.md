# Threads and inter-thread communication

Three threads run in the Tarantool process (see calls to _cord_costart_)  

1. Main transaction thread    
2. WAL (write-ahead log) thread (_wal_writer_f_)    
3. Networking (_net_cord_f_)  
4. Replication ?

Any two threads communicate using the internal _cbus_ API.  A _cbus_ consists of 2 one-way cpipes.  Two threads can create and send _cmsg_ to each other.  Various types of _cmsg_ have been defined such as _wal_request_, _iproto_msg_, _iproto_set_listen_msg_.

The iproto creates the _net_tx_bus_ for communication with the main transaction thread.  The WAL thread creates the the _writer->tx_wal_bus_ for communication with the main transaction thread.

The _cpipe_ mechanism is internally implemented as a 3-stage pipeline to reduce lock contention. The message transmitter inserts a message into the first queue, which is solely owned by it and hence requires no locking. This first queue is periodically moved to second queue. The second stage is protected by a mutex.  When the message receiver thread is ready, it moves the messages from the second stage to the third stage.  While this delayed insert of a message into the final queue increases the latency on individual message processing, it also increases throughput. 

# Indices

LIGHT (_light.h_) stands for Linear Hash Table. It uses an extensible hashing scheme using a variable bitmask over the hash value to amortize the cost of index growth during tuple inserts.

## Index and Matras  

Each index structure has a _struct matras_ allocator as a data member to allocate index entries. Matras IDs that are returned by the allocator are 32-bit. Hence each index can contain maximum 2 billion entries.

An index which wants to point the Matras ID to a new location will call _matras_touch_() (see calls in bps_tree_touch_block and light.h).

An index iterator which wants to create a snapshot will call _matras_create_read_view_(). This function is not called for primary keys, since they dont need view stability.

# Important classes/structures


**class space** (represents a user or system Table)
`{
  Handler (is a pointer to Engine to be used for table operations)  
  tuple_format (used in this space)  
  Index list : (dense and sparse)  
  space_def  
  etc  
}`


**class Index** : Derived classes are  
MemtxIndex : further derived are MemtxTree, MemtxHash, Btree, Bitset  
SophiaIndex : further derived (see code)  
SysviewIndex : further derived (see code)  


**class Engine** : Derived classes are MemtxEngine, SophiaEngine and SysviewEngine (schema operations)


**class Handler**: It is a handle to the Engine for doing insert/update/delete operations. Derived classes are MemtxSpace, SophiaSpace, SysviewSpace.


**Class txn**  
`{  
  txn_stmt (list of statements in current transaction)  
  Engine pointer  
`}  






