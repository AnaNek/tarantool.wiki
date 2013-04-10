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
