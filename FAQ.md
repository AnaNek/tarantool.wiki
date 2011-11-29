Q. Why Tarantool? 

A. Tarantool is a result of long trial and error process within Mail.Ru. It's an nth rewrite of custom in-memory data servers, developed for various web apps. At the time when Tarantool development started (2008) there were no stable and sufficiently functional open source alternatives.

Q. What's the key advantage of Tarantool compared to alternatives? 

A. Tarantool provides a fairly extensive core feature set (HASH and TREE indexes, secondary indexes, composite indexes,
asynchronous replication, hot standby, data durability) along with support for Lua stored procedures.
These two properties allow to code fast, atomic in-memory data servers which support a lot of application specific logic. The win over traditional SQL servers is in performance: low-overhead, lock-free architecture allows to serve
an order of magnitude more RPS on comparable hardware. The win over NoSQL alternatives is in flexibility: Lua allows to implement fairly complicated logic on data stored in compact format (data is easy to work with without normalization).

Q. What are your plans?

A. Cluster. Better support for transactions. Advanced replication features.

Q. Who is developing Tarantool? 

A. There is a team of 5 committers employed by Mail.ru -- their work is visible on Launchpad. We also actively engage with community -- Python and PHP drivers are written by Konstantin Cherkasoff and Alexander Kalendarev.

Q. How serious is Mail.Ru about Tarantool? 

A. Tarantool is an open source project, distributed under BSD license, and as such does not depend on any one sponsor. However, it is currently and integral part of Mail.Ru backbone, and because of that, gets a lot of support from Mail.ru.
