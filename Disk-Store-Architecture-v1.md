Disk Store Architecture v1
==========================

Why we need a disk store?
-------------------------

We want to reach the following goals:
  1. Add a support for datasets that does not fit into the memory.

  2. Eliminate the resource-heavy prefork-based snapshot mechanism and 
     implement incremental updates on the disk.

  3. Redesign the internal architecture to support new storage engines without
     breaking existing features and experiencing performance degradation.

Restrictions and suggestions
----------------------------

  + All indexes shall stay in the memory. We do not want to move all indexes
    to the disk (at least for now). An implementation should actually work as
    a combined in-memory + disk store.

  + The performance of the current in-memory features must not degrade.
    An implementation may support different kinds of spaces for in-memory only 
    and in-memory + disk modes. 

  + An IPROTO and Lua APIs must not be changed. End users should not see a
    difference when working with in-memory spaces and in-memory+disk spaces.

  + An implementation of the disk backend should be mostly optimized for
    solid state disks. 

Tuple Format API
----------------

Currently all tuples have same format. After implementing Tuple Format API
feature Tarantool will support for tuples with different internal representation
(format). An access to the tuple fields will be encapsulated
using Tuple Format API.

Tarantool Tuple will be splitted into two parts: one part is always kept
in the memory **header** and another part **tail** can be stored somewhere
else, e.g. on the disk. 

**The header part** is common for all formats and it contains:

  + Reference counter (16-bit) - without changes 
  + Arity/field number (32-bit) - without changes
  + Format identifier (16-bit)
  + Format-specified data that need to be in memory. Since all indexes
    must be in memory, a format implementation actually should keep at least
    indexed fields here.

**The tail part** contains all other tuple fields and other information that is
needed to read and decode these fields. A format implementation may use any
suitable mechanisms to store tuple fields here. For example, a tail part
can be compressed using LZO and/or offloaded into the slower (low-cost) media.

Most important methods that defined in Tuple Format API:
  + `tuple_read` - create and read tuple from fields that stored in iproto format
  + `tuple_write` - save tuple fields in iproto format.
  + `tuple_field` - return a pointer to a field prefixed with varint32 size.
    The pointer is valid until next method call.
  + `tuple_delete` - delete tuple when ref counter decreases to zero

See https://github.com/mailru/tarantool/blob/tuple-format/src/box/tuple.h#L178
for more details.

**Tuple Lifetime** (for a typical REPLACE request from iproto):

  0. Parse request and run `execute_request`.

  1. Create and read a `new_tuple` using `tuple_read`.

  2. Call `txn_replace` -> `space_replace` -> `index_replace` to push
     `new_tuple` into an in-memory index and push `old_tuple` out from the
     index.

  3. Commit WAL. On fail destroy `new_tuple` using direct call to
     `tuple_delete`.

  4. Call `tuple_ref(old_tuple, -1)` to decrease ref counter for `old_tuple`

  5. Call `tuple_set_flag(old_tuple, TEMPORARY, true)` to hint a format
     implementation that `old_tuple` is now marked as temporary.  

  6. Call `tuple_ref(new_tuple, +1)` to increase ref counter for `new_tuple`.

  7. Call `tuple_set_flag(new_tuple, TEMPORARY, false)` to hint a format
     implementation that `new_tuple` is persistent.

  8. Increase ref counter if tuple is also pushed into Lua and decrease it
     on lua_gc.

Tuple Offload
-------------

A format implementation may offload tails at any time.
If tuple is marked as TEMPORARY then tails can only be offloaded into temporary
storage. All data in the storage must be ignored after restart.

LSM API
-------

```C
struct lsm_ref {
	/* some information that is needed to locate tuple on the disk */
}

struct lsm_slice {
	const void *data;
	size_t size;
};

const struct lsm_ref *
lsm_put(const struct lsm_slice *key, const struct lsm_slice *val);

const struct lsm_slice * /* val */
lsm_get(const struct lsm_ref *ref);

const struct lsm_slice * /* val */
lsm_del(const struct lsm_ref *ref);

struct tuple_disk_meta {
	const struct lsf_ref *ref;
}
```

Q: how to update lsm_ref after merge?
