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

## How to add a new source file to the project

## External libraries and tools in use
### Ragel State Machine Compiler
### libev event loop
### 

