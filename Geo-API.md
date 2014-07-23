## The task

We need not only to be able to find the nearest neighbor, or a surrounding
polygon, but answer questions like "where is the nearest restaurant of this
chain" or "where is the nearest grocery shop".

Therefore:

* we need to follow the design of PostgreSQL GIST API and index. 
  This index uses 5 user-supplied callbacks:

  - merge
  - split
  - distance
  - penalty 
  - consistency
  
  These callbacks allow the user to parameterize a multi-dimensional
  index with function which 'map' non-spatial dimensions to a
  multi-dimensional tree.

* these callbacks can be defined in Lua, at the time when the index
 is defined. For example:
```lua
create_our_index('unique_name', {cb1 = foo1, ...}),
```
* it should be possible to pass into the index definition a function
  object, not only a function name. QQQ: how to persist such 
  an index definition on disk?

* to store spatial types, we do not have to extend MessagePack with
  a custom type, but instead could follow PostgreSQL road, where 
  anything that looks like a duck (a point or a polygon) is treated
  as a duck. For example, a point could be defined with an array 
  of two coordinates. A polygon could be defined as an array of points
  (array of arrays of numbers).
  This is possible to do since almost all spatial operations define
  the type of object they expect as input (a point, a line, etc).

For example:

* point: x, y
* line: point, point 
* rectangle: point, point
* polylie: point, point, point , ...
* polygon: point, point, point , ...

In other words, the only difference between a line and a rectangle
is in the usage.

1. As long as the only difference between a line and a rectangle is in the
   usage, the GIST functions may simply expect generic MessagePack types
   (arrays of floats, arrays of arrays of floats), and interpret them
   depending on the semantics of the function. I.e. INTERSECTS(polygon,
   polygon), which normally expects two polygons, would expect two 
   arrays of points, LAYS-WITHIN(point, polygon) would expect
   an array of floats and then an array of arrays of floats.
1. the only exception would be with circles and ellipses, which expect a
   point and a radius, or a point and two radiuses. 

To sum up:
* `[x, y]` - is a point, (aka a 'zero' rectangle, a line, etc)
* `[[x1,y1],[x2,y2]]` - a line or a rectangle
* `[[x,y], r]` or `[r, [x,y]]` - a circle 
* `[[x1,y1],[x2,y2],...]` - an arbitrary polygon, polyline

Indexing works similarly to other Tarantool indexes: type of object stored
must match the type of the index, and this is checked at indexing time.

================================================================================
R-Tree Index
================================================================================

Postgres 8.x
------------


Support for R-Tree index was dropped after 8.1. The documentation suggests to
use new GiST-based R-Tree.

Supported operators [*](#ref_postgres_geometry_function):

* `<<` - Is strictly left of?  ```circle '((0,0),1)' << circle '((5,0),1)'```
* `&<` - Does not extend to the right of? ```box '((0,0),(1,1))' &< box '((0,0),(2,2))'```
* `&>` - Does not extend to the left of?  ```box '((0,0),(3,3))' &> box '((0,0),(2,2))'```
* `>>` - Is strictly right of? ```circle '((5,0),1)' >> circle '((0,0),1)'```
* `<<|` - Is strictly below?  ```box '((0,0),(3,3))' <<| box '((3,4),(5,5))'```
* `&<|` - Does not extend above?  ```box '((0,0),(1,1))' &<| box '((0,0),(2,2))'```
* `|&>` - Does not extend below?  ```box '((0,0),(3,3))' |&> box '((0,0),(2,2))'```
* `|>>` - Is strictly above?  ```box '((3,4),(5,5))' |>> box '((0,0),(3,3))'```
* `~` - Contains?   ```circle '((0,0),2)' ~ point '(1,1)'```
* `@` - Contained in or on? ```point '(1,1)' @ circle '((0,0),2)'```
* `~=` - Same as? ```polygon '((0,0),(1,1))' ~= polygon '((1,1),(0,0))'```
* `&&` - Overlaps? ```box '((0,0),(1,1))' && box '((0,0),(2,2))'```

References:

1. http://www.postgresql.org/docs/8.1/static/indexes-types.html
   <a id="ref_postgres_index_types"></a>

2. http://www.postgresql.org/docs/8.1/static/functions-geometry.html
   <a id="ref_postgres_geometry_function"></a>

PostGIS 2.0
------------

http://postgis.net/

Manual:
http://postgis.net/stuff/postgis-2.0.pdf

FAQ section in the manual:
> Early versions of PostGIS used the PostgreSQL R-Tree indexes. However,
> PostgreSQL R-Trees have been completely discarded since version 0.6, and
> spatial indexing is provided with an R-Tree-over-GiST scheme. Our tests have
> shown search speed for native R-Tree and GiST to be comparable. Native
> PostgreSQL R-Trees have two limitations which make them undesirable for use
> with GIS features (note that these limitations are due to the current
> PostgreSQL native R-Tree implementation, not the R-Tree concept in general):
