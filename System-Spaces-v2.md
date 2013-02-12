
System Spaces
=============

Moving metadata to the system data dictionary, an overall plan and a
step by step instruction for the first step.

Space #-1: `space`
-------------------------

**Fields:**

+ `space_id`: NUM - autoincrement, an internal identifier which is needed to
   maintain consistency in system spaces
+ `name`: STR - space name - must be unique
+ `no`: NUM - space number for binary protocol, user-is_defined, `(0, SPACE_NO_MAX)`
+ `arity`: NUM - if not zero then space tuples must have exactly `arity` fields
    (deprecated and will be removed in the future versions)
+ `flags`: NUM = {`IS_TEMPORARY`} bit flags

**Indexes:**

+ `pk`: HASH, unique=1, {`space_id`}
+ `name`: HASH, unique=1, {`name`} - `name` uniqueness
+ `no`: HASH, unique=1, {`no`} - `no` uniqueness

**Before Trigger:**

```C
before(old_tuple, new_tuple) {
    if (new_tuple != NULL) {
        if (new_tuple.field_count != 4)
            raise();
        if (!name_is_valid(new_tuple.name)
            raise();
        if (new_tuple.no >= SPACE_NO_MAX)
            raise();
        if (new_tuple.flags & IS_TEMPORARY == 0)
            raise(); /* remove in future */

        if (old_tuple != NULL) {
            if (old_tuple.space_id != new_tuple.space_id)
                raise();

            if (!space_is_empty(old_tuple.space_id)) {
                if (old_tuple.arity != new_tuple.arity)
                    raise();
            }
        }
    } else /* old_tuple != NULL */ {
        if (!space_is_empty(old_tuple.space_id))
            raise();

        delete from space_field where space_id = old_tuple.space_id;
        delete from index where space_id = old_tuple.space_id;
        delete from index_field where space_id = old_tuple.space_id;
        delete from trigger where space_id = old_tuple.space_id;
    }

    return new_tuple;
}
```

**After Trigger:**

```C
after(old_tuple, new_tuple) {
    if (old_tuple != NULL)
        invalidate_space_cache(old_tuple.space_id);
}
```

Space #-2: `space_field`
-------------------------

**Fields:**

+ `space_id`: NUM - space identifier (it is not `space.no`!)
+ `no`: NUM - field number for iproto binary protocol. user-is_defined, `(0, FIELD_NO_MAX)`
+ `name`: STR field name
+ `type`: NUM field type

**Indexes:**

+ name: TREE, {`space_id`, `name`}, unique=1 - `name` uniqueness
+ no: TREE, {`space_id`, `no`}, unique=1 - `no` uniqueness

**Before Trigger:**

```C
before(old_tuple, new_tuple) {
    if (new_tuple != NULL) {
        if (new_tuple.field_count != 4) raise();
        if (new_tuple.no >= FIELD_NO_MAX) raise();
        if (!name_is_valid(new_tuple.name)) raise();

        if (old_tuple != NULL) {
            if (old_tuple.space_id != new_tuple.space_id)
                raise();

            if (!space_is_empty(new_tuple.space_id) ||
                field_is_used_by_index(new_tuple.space_id, new_tuple.no)) {

                if (old_tuple.no != new_tuple.no)
                    raise();

                if (old_tuple.type != new_tuple.type)
                    raise();
            }
        } else {
            if (!space_is_defined(new_tuple.space_id))
                raise();
            
            if (!space_is_empty(new_tuple.space_id)) {
                raise();
            }
        }
    } else /* old_tuple != NULL */ {
        if (!space_is_empty(new_tuple.space_id) ||
            field_is_used_by_index(new_tuple.space_id, new_tuple.no)) {
            raise();
        }

        delete from trigger where space_id = old_tuple.space_id
    }

    return new_tuple;
}
```

**After Trigger:**

```C
after(old_tuple, new_tuple) {
    if (old_tuple != NULL)
        invalidate_space_cache(old_tuple.space_id);
}
```

Space #-3: `index`
--------------------------

**Fields:**

+ `index_id`: NUM - autoincrement, an internal identifier which is needed to
   maintain consistency in system spaces
+ `name`: STR index name
+ `no`: NUM - index number for binary protocol, user-is_defined, `(0, INDEX_NO_MAX)`
+ `space_id`: NUM - space identifier
+ `type`: NUM index type (TREE, HASH, BITSET)
+ `is_unique`: NUM

**Indexes:**

+ `name`: TREE, unique=1, {`space_id`, `name`} - `name` uniqueness
+ `no`: TREE, unique=1, {`space_id`, `no`} - `no` uniqueness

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

        if (!space_is_defined(new_tuple.space_id))
            raise();

        if (!space_is_empty(new_tuple.space_id))
            raise();

        if (old_tuple != NULL) {
            if (old_tuple.index_id != new_tuple.index_id)
                raise();

            if (old_space.space_id != new_space.space_id)
                raise();
        }
    } else /* old_tuple != NULL */ {
        if (!space_is_empty(new_tuple.space_id))
            raise();

        delete from index_field where index_id = old_tuple.index_id
    }

    return new_tuple;
}
```

**After Trigger:**

```C
after(old_tuple, new_tuple) {
    if (old_tuple != NULL)
        invalidate_space_cache(old_tuple.space_id);
}
```

Space #-4: `index_field`
-------------------------

**Fields:**

+ `space_id`: NUM - space identifier
+ `index_id`: NUM - index identifier
+ `no`: NUM - field number for binary protocol, user-is_defined,
   `(0, FIELD_NO_MAX)`
+ /* `type`: NUM index field type (case sensitive, case insensitive, etc.) */ 
  add later

**Indexes:**

+ `pk`: TREE, unique=1, {`space_id`, `index_id`, `no`} (use partial keys)

**Before Trigger:**

```C
before(old_tuple, new_tuple) {
    if (new_tuple != NULL) {
        if (new_tuple.field_count != 3)
            raise();
        if (new_tuple.no >= FIELD_NO_MAX)
            raise();
        if (!name_is_valid(new_tuple.name)
            raise();

        if (!space_is_defined(new_tuple.space_id))
            raise();
        if (!index_is_defined(new_tuple.index_id))
            raise();
        if (!space_is_empty(new_tuple.space_id))
            raise();

        if (!space_field_is_defined(new_tuple.space_id, new_tuple.no))
            raise();

        if (old_tuple != NULL) {
            if (old_tuple.index_id != new_tuple.index_id)
                raise();

            if (old_space.space_id != new_space.space_id)
                raise();

            if (old_tuple.no != new_tuple.no)
                raise();
        }
    } else /* old_tuple != NULL */ {
        if (!space_is_empty(new_tuple.space_id))
            raise();
    }

    return new_tuple;
}
```

**After Trigger:**

```C
after(old_tuple, new_tuple) {
    if (old_tuple != NULL)
        invalidate_space_cache(old_tuple.space_id);
}
```

Space #-5: `trigger`
-------------------------

**Fields:**

+ `trigger_id`: NUM - trigger identifier
+ `space_id`: NUM - space identifier
+ `type`: NUM = {`BEFORE`, `AFTER`}
+ `lang`: NUM = {`builtin`, `lua`, `js`, etc.}
+ `fun`: STR field type
+ `args`: ... (stored inline)

**Indexes:**

+ `pk`: TREE, {`trigger_id`}, unique=1
+ `type`: TREE, {`space_id`, `type`}


```C
before(old_tuple, new_tuple) {
    if (new_tuple != NULL) {
        if (new_tuple.field_count < 5)
            raise();
        if (!lang_is_valid(new_tuple.lang)
            raise();
        if (!name_is_valid(new_tuple.fun)
            raise();

        if (!space_is_defined(new_tuple.space_id))
            raise();
    }

    return new_tuple;
}
```

**After Trigger:**

```C
after(old_tuple, new_tuple) {
    if (old_tuple != NULL)
        invalidate_space_cache(old_tuple.space_id);
}
```

TBD: how to add `on_connect`/`on_disconnect` triggers to this space?

Notes
-----

+ System spaces should contain information about itself, including triggers.
+ Service triggers must be implemented in same way as a regular triggers.
+ At a first step all new spaces must have 'IS_TEMPORARY' flag
+ Since all triggers are just checks - Lua can be used for implementation
