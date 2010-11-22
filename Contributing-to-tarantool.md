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
Once coding is ready, please submit a patch to tarantool-developers mailing list on Launchpad. 
Some additional rules apply to the submitted changeset and changeset comments:
* they should reference the branch you're working on
* for a bug, a link to the bug report should be included, as well as bug sinopsys
* for a blueprint, please include the blueprint name or link to the blueprint.
These rules help cross-linking patches and tasks, and ease the code review process.

After your patch is reviewed and approved, you should make a pull request on github. 
Shortly, your patch will be pulled into the master branch.

todo: add a sequence of git commands necessary to create a branch for a blueprint,
and generate an email for a patch.
### Guidelines for commit messages
* Please include a reference to the blueprint or bug in your commit
* Use well-formed English sentences that start with a Capital letter and end with a dot.
* Also mention the basic part of the tool that you're working on in square brackets, e.g.:
    * [core] -- for changes in tarantool execution framework
    * [box] -- for changes in silverbox storage

## How to add a new source file to the project

## Existing branches
* box-select-fields - should we remove it?
* core-config-reread -  re-read the config fly on the fly, https://blueprints.launchpad.net/tarantool/+spec/runtime-reconf
* mail.ru - mail.ru fixes, https://blueprints.launchpad.net/tarantool/+spec/remove-mailru-extentions
* sarch-unstable - 
* perl-iproto-async - asynchronous perl client
* silverspoon-combotree - B-Tree for opengraph, 
* silverspoon-import - 

## External libraries and tools in use
### Ragel State Machine Compiler
### libev event loop
### 

