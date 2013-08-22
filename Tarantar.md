## tarantar - tarantool xlog compression utility

### Overview

Tarantar is used to make periodic snapshot files from a previously
created snapshot and xlog files.

It uses tarantool configuration file for a work.

In difference with tarantool, it tries to save memory by indexing only
key-part of a tuple and taking a reference to the tuple on disk.

Moreover, result key size is calculated as a sum of a key types
used for a tarantool composite index. And if any key has type of STR or the
total key sum is more than 20 bytes then tarantar will take SHA1
checksum from every key that are destinated for a such index.

Due to the fact that tarantool update operation can update
primary key, tarantar have to save full updated tuple in-memory.

So, it's possible to assume total memory usage for a index
used by tarantar as minimal as 13 bytes and max is 29 bytes +
correction for a updated keys. For example, if a data set has 50M
string keys total memory consuption ideally would be something
near 1.6G + correction for a updates keys.

The used indexing scheme is most beneficial for a sutiations
where source data have small keys and large values.

### How to use it

_tarantar -c tarantool.cfg_

Tarantool configuration file must be specified with configured
**snap_dir** and **wal_dir** options.

Also, it is possible to put hard limit on total memory consumption
by with **--limit** options. Set periodic intervals in which it will try
to take a new snapshot or to specify start lsn number.
