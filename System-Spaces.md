Moving metadata to the system data dictionary,
an overall plan and a step by step instruction
for the first step.
    

1. System space configuration.

```
struct space
{
    int id;
    int arity;
    string name;
    type default_type;
};
```

- do not add non-existing flags in the first spec, therefore:

```
struct space
{
    int id;
    string name
    int arity;
    int pk;
    {name, type} default_type;
    array{name, type} fields; -< stored inline
    array{trigger} before_replace; -< stored in a separate space
    array{trigger} after_replace; -< stored in a separate space
};
```

```
struct index
{
    int id;
    int space_id;
    srting name;
    array[field_no] fields;
};
```

- CREATE SPACE

box.insert(box.super, "name");


-> 
  1. invoke before trigger "check" -> check that the data is consistent
  2. invoke before_trigger "defaults" -> fill in all the default
     values, generate space id
  3. do replace
  4. invoke after trigger "space_new"
  5. invoke after LUA trigger "pushspace"


what happens if any of these steps fails?

1-2 -> abort insert
3 -> rollback transaction
4: remove all the effects of space_new and rollback transaction
5: remove all the effects of step 4 and 5 and rollback transaction

- CHANGE SPACE NAME

box.update(box.super, "name", "=p", 0, "new_name")

-> 1. invoke before trigger "check":
      it sees "old_tuple", and validates that it's safe to
      modify the tuple
   2. invoke before_trigger "defaults" -> does nothing,
      since all defaults are already filled in
   3. do replace
   4. invoke after trigger "space_new", which gets old_tuple
      so it does nothing, because 1. ensures that there is 
      nothing to change (or changes the reference to the tuple
      which describes this space).
   5. invoke after Lua trigger "pushspace".

- GIVE NAME TO A FIELD IN A SPACE

box.update(box.super, "space_name", "name);

-> 1. 

- GIVE TYPE TO A FIELD IN A SPACE

box.update(box.super, "space_name", "=p=p=p",
                      -1, "name", "str", -1, "name2", "num");

-> chec


- DELETE SPACE

 -> check if the space can be deleted
 -> remove records
 -> delete from space hash
 -> invoke pushspace

- CREATE INDEX 
- DELETE INDEX.


