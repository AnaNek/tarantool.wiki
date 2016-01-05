# Threads and inter-thread communication

Three threads run in the Tarantool process (see calls to cord_costart)  

1. Main transaction thread    
2. WAL (write-ahead log) thread (wal_writer_f)    
3. Networking (net_cord_f)
( Also replication ? )

Any two threads communicate using the internal “cbus” API.  A cbus consists of 2 one-way cpipes.  Two threads can create and send "cmsg" to each other.  Various types of "cmsg" have been defined such as wal_request, iproto_msg, iproto_set_listen_msg.

The iproto creates the "net_tx_bus" for communication with the main transaction thread.  The WAL thread creates the the writer->tx_wal_bus for communication with the main transaction thread.

The cpipe mechanism is internally implemented as a 3-stage pipeline to reduce lock contention. The message transmitter inserts a message into the first queue, which is solely owned by it and hence requires no locking. This first queue is periodically moved to second queue. The second stage is protected by a mutex.  When the message receiver thread is ready, it moves the messages from the second stage to the third stage.  While this delayed insert of a message into the final queue increases the latency on individual message processing, it also increases throughput. 

