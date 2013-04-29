System Spaces
=============

Moving metadata to the system data dictionary, an overall plan and a
step by step instruction for the first step.

Space #-1: `space`
-------------------------

**Fields:**

+ `space_no`: NUM - space number for binary protocol, user-is_defined, `(0, SPACE_NO_MAX)`
+ `name`: STR - space name - must be unique
+ `arity`: NUM - if not zero then space tuples must have exactly `arity` fields
    (deprecated and will be removed in the future versions)
+ `flags`: NUM = {`IS_TEMPORARY`} bit flags
+ `field_no`: NUM, `field_type`: NUM, ... field types (stored inline)

**Indexes:**

+ `pk`: TREE, unique=1, {`no`} - primary key + `no` uniqueness
+ `name`: TREE, unique=1, {`name`} - `name` uniqueness

**Before Trigger:**

```C
before(old_tuple, new_tuple) {
    if (new_tuple != NULL) {
        if (new_tuple.field_count < 4)
            raise();
        if (!name_is_valid(new_tuple.name)
            raise();
        if (new_tuple.no >= BOX_SPACE_MAX)
            raise();
        if (new_tuple.flags & IS_TEMPORARY == 0)
            raise(); /* remove in future */
            
        /* Check field descriptions */

        if (old_tuple != NULL) {
            if (old_tuple.no != new_tuple.no)
                raise();

            if (!space_is_empty(old_tuple.no)) {
                if (old_tuple.arity != new_tuple.arity)
                    raise();
            }
        }
    } else /* old_tuple != NULL */ {
        if (!space_is_empty(old_tuple.space_no))
            raise();

        delete from index where space_no = old_tuple.space_no;
        delete from trigger where space_no = old_tuple.space_no;
    }

    return new_tuple;
}
```

**After Trigger:**

```C
after(old_tuple, new_tuple) {
    if (old_tuple != NULL)
        invalidate_space_cache(old_tuple.space_no);
}
```

Space #-2: `index`
--------------------------

**Fields:**

+ `space_no`: NUM - space identifier
+ `index_no`: NUM - index number for binary protocol, user-is_defined, `[0, INDEX_NO_MAX)`
+ `name`: STR index name
+ `type`: NUM index type (TREE, HASH, BITSET)
+ `is_unique`: NUM
+ `field_no`: NUM,  ... field numbers (stored inline)

**Indexes:**

+ `pk`: TREE, unique=1, {`space_no`, `index_no`} - `no` uniqueness
+ `name`: TREE, unique=1, {`space_no`, `name`} - `name` uniqueness

**Before Trigger:**

```C
before(old_tuple, new_tuple) {
    if (new_tuple != NULL) {
        if (new_tuple.field_count != 7)
            raise();
        if (new_tuple.index_no >= INDEX_NO_MAX)
            raise();
        if (!name_is_valid(new_tuple.name)
            raise();

        if (!space_is_defined(new_tuple.space_no))
            raise();

        if (!space_is_empty(new_tuple.space_no))
            raise();

        /* Check field numbers */

        if (old_tuple != NULL) {
            if (old_tuple.index_no != new_tuple.index_no)
                raise();

            if (old_space.space_no != new_space.space_no)
                raise();
        }
    } else /* old_tuple != NULL */ {
        if (!space_is_empty(new_tuple.space_no))
            raise();
    }

    return new_tuple;
}
```

**After Trigger:**

```C
after(old_tuple, new_tuple) {
    if (old_tuple != NULL)
        invalidate_space_cache(old_tuple.space_no);
}
```

Notes
-----

+ System spaces should contain information about itself, including triggers.
+ Service triggers must be implemented in same way as a regular triggers.
+ At a first step all new spaces must have 'IS_TEMPORARY' flag
+ Since all triggers are just checks - Lua can be used for implementation

Current state
--------------

https://github.com/mailru/tarantool/tree/system-spaces-v2

**TODO:**

0. Review the patch again and refactor it
1. Preserve triggers when altering (need something like rlist_change_head)
2. Add more tests for altering non-empty spaces
3. Write documentation
4. Lua interfaces for triggers
5. space_config_convert - use struct space_meta and struct index_meta
6. Add formatter for metaspaces into tarantool --cat
7. Table names in tarantool client
8. CREATE TABLE in command line client
9. Update SHOW CONF to display actual schema space

**Wish list:**

+ Upgrade/Downgrade (reserve some fields for future use)
+ Field names && flags definitions 

