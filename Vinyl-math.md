### Definitions:
```
N - total number of tuples stored in vinyl
D - total amount of data stored in vinyl
Mm - memory quota of vinyl in-memory index
Mp - memory spent by page inexes
M = Mm + Mp - total memory quota of vinyl
A = D / N - average tuple size
```

### Run/Page
When run is being written to disk it is split to pages. For every page minimal and maximal keys are stored in page index, that is stored in memory. During search in run normal case is when we read one and only page from disk.

Let's define
```
p - average number of tuples in page
P = p * A - average amount of data in page
Np = D / P - total number of pages in vinyl
```

Page index stores two tuples (min and max) in memory for every page, so
```
Mp = 2 * Np * A = 2 * D * A / P = 2 * D / p
```
Goal 1: We want that every select reads a constant amount of data from disk.

This is simply achieved by fixing P in engine settings. But in this case amount if memory needed for page indexes will be proportional to average tuple size. I.e. for every byte of data on disk we'll need such an amount of memory for page indexes:
```
Mp / D = 2 * A / P
```
Goal 2: We want to limit the amount of memory needed for page to make it at least proportional to D. So we set Mp / D = X = constant in engine settings, for example X = 0.05 = 5%.

In this case we just set constant p = 2 / X. But average read size from disk will depend on average tuple size:
```
P = p * A = 2 * A / X
```
Goal 3: We want some average behaviour between goal 1 and goal 2

Still thinking
