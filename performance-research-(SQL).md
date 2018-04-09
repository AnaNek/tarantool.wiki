# Motivation
Tarantool (memtex) is an in-memory engine and It doesn't waste time to locks and synchronizations. Moreover, Tarantool can avoid writes to a disk.

Tarantools advantages:
- no locks
- no random disk writes

Tarantools disadvantages:
- single threaded
- any iteration over index is random reads from RAM (tuples are allocated in slabs)

There is an assumption that this architecture should help beat ordinary SQL databases.

# Purposes of research
- find performance bottlenecks
- compare the speed of Tarantool SQL with other DBs on different workloads
- beat other DBs

# Plan
- [ ] enable LTO _(It has to be done first because it influences perf results and can hide a real bottle-neck)_
- [ ] look at perf results on different workloads
  - [x] small selects `select 1`
  - [ ] huge selects
    - [x] `select summ()`
      - [x] sequential
      - [x] random
    - [ ] `select join`
  - [ ] select over `net.box`
  - [x] compare speed to `C` implementation of the same query
- [ ] investigate [existing benchmarks](https://github.com/tarantool/tarantool/wiki/SQL-performance-benchmarks) which shows thar Tarantool is slower (they are possibly do not 100% of Tarantool`s power)
- [ ] hint patch investigation (store data for comparition straight in btree)
  - [ ] btree research
    - [ ] Influence of cache misses in btree because of binary search in a block (possibly 64b sized blocks can be faster)
    - [ ] prefetch operation influence (async work with memory)

# Select sum plan
- [x] select sequential
- [ ] select random
   - [x] with hints (covering indexes)
   - [x] select random analyze cache-mise cnt 
     - fetch (80% tuple_ref(cache misses), 7% bps_tree_memtex_tree_get_leaf_safe, 5% matras_view_get_no_check)
     - insert (60% compare(memory), 10% tuple_compare(cache miss), 14% bps_tree_memtex_tree_collect_path(memory) )

# Enable LTO plan
Tarantool fails to start when compiled with LTO because linker ignores `-Wl,--dynamic-list,${exports_file}` option
- [x] create small prog to repeat exports problem
  - [x] see that LTO works
  - [x] see that on LTO enable exports disappear
  - [x] try to build with the gold linker (the same result)
  - [x] build with `-rdynamic` (exports preserved, binary changed)
- [x] compile with clang (the same result)
- [x] build with lto and `-rdynamic` (speed decreased?)
  - [X] write a [cpu/memory bound test which measures performance on different revisions](https://gist.github.com/Khatskevich/31a2da6ab46ce903120e7a03d65966db)
- [x] check `__attribute__((used))` (dynamic-list start working!) -> problem possibly in ld
- [x] Write [minimal problem reproducer](https://gist.github.com/Khatskevich/54771081aefbc8420d79fdcfb65d2662), which shows the export-lto-used problem
- [ ] Fix cmake to build with lto in case of new binutils

# Known problems
- lots of `memcpy` and `malloc` in SQL engine
  - ephemeral tables work inefficiently
  - extra memcpy's on inserts to any table
- the absence of prepared statements (query recompiling on each request)
- the same core for query compilation and execution
- single-threaded scan
- scan -> random reads (cache locality is not used)
- _minor_ not covering b-tree indexes (random reads on any comparison)


# Related links
- [lua tables faster then Tarantool spaces 250x (interesting sequential scan test results)](https://github.com/tarantool/tarantool/issues/458#issuecomment-53895929)


