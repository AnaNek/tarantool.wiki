-------------------------------------------------------------------------------
 Fibers
-------------------------------------------------------------------------------

=================================
How I implement producer-consumer
=================================

Start one fiber for producer and one fiber for consumer.
Use :func:`fiber.channel()` to exchange data and synchronize.

.. code-block:: lua

    #!/usr/bin/env tarantool

    local fiber = require('fiber')
    local function consumer_loop(ch, i)
        -- initialize consumer synchronously or raise an error()
        fiber.sleep(0) -- allow fiber.create() to continue
        while true do
            local data = ch:get()
            if data == nil then
                break
            end
            print('consumed', i, data)
            fiber.sleep(math.random()) -- simulate some work
        end
    end

    local function producer_loop(ch, i)
        -- initialize consumer synchronously or raise an error()
        fiber.sleep(0) -- allow fiber.create() to continue
        while true do
            local data = math.random()
            ch:put(data)
            print('produced', i, data)
        end
    end

    local function start()
        local consumer_n = 5
        local producer_n = 3

        -- Create a channel
        local ch_size = math.max(consumer_n, producer_n)
        local ch = fiber.channel(ch_size)

        -- Start consumers
        for i=1, consumer_n,1 do
            fiber.create(consumer_loop, ch, i)
        end

        -- Start producers
        for i=1, producer_n,1 do
            fiber.create(producer_loop, ch, i)
        end
    end

    start()
    print('started')


The example above demonstrate multi-producer + multi-consumer scheme.
Feel free to tweak channel size to control the number of simultaneous tasks
waiting for processing.
