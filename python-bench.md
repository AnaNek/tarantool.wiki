Что мы узнали:
1) list comprehensions работают медленнее чем list():
```
In [9]: %timeit list(bench.id_generate_serial(10, 100000))
10 loops, best of 3: 59.6 ms per loop

In [10]: %timeit list(bench.id_generate_serial(10, 100000))
10 loops, best of 3: 57.6 ms per loop

In [11]: %timeit list(bench.id_generate_serial(10, 100000))
10 loops, best of 3: 57.9 ms per loop
```
против
```
In [12]: %timeit [k for k in bench.id_generate_serial(10, 100000)]
10 loops, best of 3: 64.1 ms per loop

In [13]: %timeit [k for k in bench.id_generate_serial(10, 100000)]
10 loops, best of 3: 63.6 ms per loop

In [14]: %timeit [k for k in bench.id_generate_serial(10, 100000)]
10 loops, best of 3: 67.2 ms per loop
```