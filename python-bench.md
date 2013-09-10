Что мы узнали:

1. list comprehensions работают медленнее чем list():
```
In [9]: %timeit list(bench.id_generate_serial(10, 100000))
10 loops, best of 3: 59.6 ms per loop
10 loops, best of 3: 57.6 ms per loop
10 loops, best of 3: 57.9 ms per loop
```
против
```
In [12]: %timeit [k for k in bench.id_generate_serial(10, 100000)]
10 loops, best of 3: 64.1 ms per loop
10 loops, best of 3: 63.6 ms per loop
10 loops, best of 3: 67.2 ms per loop
```
где id_generate_serial - генератор:
``` python
def id_generate_serial(size=6, _len=1000):
    num = 0
    while num < _len:
        yield str(num).rjust(size, '0')
        num += 1
```

2. Во время бенчмарка нужно прогонять два варианта - мало больших списков и много маленьких списков.
3. сравниваться должны cStringIO(StringIO в разы более медленная версия), struct и string.join.

[8:53:03 PM] bigbes: cstringio_precreate =  0.814479637146

join_precreate =  0.626582074165

и

cstringio_realtime =  0.880712270737

join_realtime =  0.566886234283

realtime - когда в реальном времени создается информация и join происходит

precreate - создается до.

100 строк по 10 байт джойнятся и так 1000 раз.

[8:53:18 PM] bigbes: в любом случае ''.join() работает быстрее cStringIO

[8:53:32 PM] bigbes: дальше надо сравнивать с struct, тут менее очевидно

[8:53:40 PM] bigbes: позже этим займусь, сейчас домой, а то я устал

[8:54:55 PM] bigbes: причем, кстати, по struct надо будет гонять два вида тестов: 

pack и pack_into. buf - насколько я понимаю, преалокейченая строка

[8:55:45 PM] bigbes: или ctypes buffer

http://paste.ubuntu.com/6088797/