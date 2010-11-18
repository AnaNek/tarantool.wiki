# Contributing to tarantool

## Coding guidelines

We adhere to [[Linux kernel coding style|http://www.kernel.org/doc/Documentation/CodingStyle]] with very few exceptions, all listed below:

* please put function return type on its own line, for example:
```c
static struct box_tuple *
index_find_hash_num(struct index *self, void *key)
{
        ...
}
```

## Submitting a patch for review

While we're using git for revision control, the project is hosted on Launchpad and uses its blueprints and bug system.
To work on a task, please choose or create a blueprint or bug you plan to work on, and get the specification approved.
Once coding is ready, please submit a patch to tarantool-developers mailing list on Launchpad. After your patch is reviewed
and approved, you should make a pull request on github. Shortly, your patch will be pulled into the master branch.

## How to add a new source file to the project

## External libraries and tools in use
### Ragel State Machine Compiler
### libev event loop
### 

