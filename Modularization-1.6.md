### Tarantool v1.6 modularization proposal

    **/client**
        client.lua
        ...
        tarantool # symlink to tarantool_box
        # it is also possible to make client as tarantool lua module

    **/lib**
        bitset
        bit
        msgpuck
        salad
        small

    **/runtime**

        cpu_features
        crc32
        trace

        exception
        scope_guard
        pthread
        util
        say

        memory

        coro
        fiber

        tbuf
        iobuf

        coeio
        coio_buf
        coio
        evio
        sio
        fio

        admin

        ipc
        mutex

        lua/
            admin
            fiber
            ipc
            socket
            utils

        tarantool_box # binary

    **/box**

        errcode
        errinj

        iproto
        iproto_constants
        iproto_port


        log_io
        recovery
        replica.cc
        replica.1.5.cc
        replication

        trigger
        session

        port

        tuple
        tuple_update

        schema
        space
        request
        txn

        box
        alter

        key_def
        bitset_index
        hash_index
        tree_index

        lua/

    **/modules**

        sql
        mysql
        pg
        sophia
        cjson
        msgpack
        yaml
        uuid

        httpd
        queue

        ...
        linenoise
        client?
