Disk Store Architecture v1
==========================

Why we need a disk store?
-------------------------

We want to reach the following goals:
  1. Add a support for datasets that does not fit into the memory.

  2. Eliminate the resource-heavy prefork-based snapshot mechanism and 
     implement incremental updates on the disk.

  3. Redesign the internal architecture to support new storage engines without
     breaking existing features and experiencing performance degradation.

Restrictions and suggestions
----------------------------

  + All indexes shall stay in the memory. We do not want to move all indexes
    to the disk (at least for now). An implementation should actually work as
    a combined in-memory + disk store.

  + The performance of the current in-memory features must not degrade.
    An implementation may support different kinds of spaces for in-memory only 
    and in-memory + disk modes. 

  + An IPROTO and Lua APIs must not be changed. End users should not see a
    difference when working with in-memory spaces and in-memory+disk spaces.

  + An implementation of the disk backend should be mostly optimized for
    solid state disks. 
