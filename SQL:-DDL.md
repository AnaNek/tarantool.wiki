#Problem statement

SQLite utilizes `sqlite_master` TABLE to maintain a persistent list of tables, indices, views and triggers. 
In our fork, SQL tables and indices are backed by Tarantool spaces and indices, respectively. Since Tarantool is already capable of tracking its own spaces and indices, `sqlite_master` looks largely redundant.

Since `sqlite_master` is to be removed, it's necessary to redesign the schema handling.

In the following sections, we provide information on Tarantool spaces and indices. Then we document the original SQLite schema design. We conclude with the new design proposal.

## Spaces and Indices in Tarantool

Tarantool spaces are listed in `_space` system space. Indices are listed in `_index`.

### _Space Trivia

```sql
CREATE TABLE _space (
  id INT PRIMARY KEY,
  owner INT,
  name TEXT,
  engine TEXT,
  field_count INT,
  opts,
  format
)
```
 
 * `id` — spaces are identified by the numeric id;
 * `owner` — owner id;
 * `name` — space name;
 * `engine` — `vynil` or `memtx`;
 * `field_count` — number of fields in a tuple, enforced, 0 — variable length tuples;
 * `opts` — ex: `{"temporary": true}`;
 * `format` — description of tuple fields, not enforced, ex: `[{"name": "column1", "type": "number"}, ...]`.

### _Index Trivia

```sql
CREATE TABLE _index (
  id INT,
  iid INT,
  name TEXT,
  type TEXT,
  opts,
  parts,
  PRIMARY KEY (id, iid)
)
```

 * `id` — owning space id;
 * `iid` — numeric id, indices are identified by `(id, iid)` tuple;
 * `name` — index name;
 * `type` — ex: `tree`;
 * `opts` — ex: `{"unique": true}`;
 * `parts` — index key description: column numbers and types, ex: `[[0, "scalar"], [1, "scalar"]]`. 

A space may lack indexes. In order for the space to be capable of storing data at least one index is required. An index with `iid` 0 is the primary index (the name doesn't matter). Creating secondary index before the primary is not permitted. Names and iid-s scope is the owning space. Unlike SQL, two indexes with the same name may coexist provided that they belong to different spaces.

### Triggers in Tarantool Spaces

Tarantool takes holistic approach to data management — `_space` and `_index` are regular spaces. They are persisted and replicated in exactly the same way regular spaces are. Every space has a list of triggers attached. Triggers fire when a tuple is inserted, removed or updated. When an entry in `_space` or `_index` is modified, triggers fire. Consider for instance the following tuple inserted in `_space`: 

```[1000, 1, "test", "memtx", 0, {}, []]```.

The system trigger creates a new space object and initialises it with the provided options. The object is added to internal hash table. Now it is possible to attempt storing and retrieving data from space `1000` (though these attempts will ultimately fail since the space lacks indices yet).

### Transactions and `_space`

There's one burning issue: `_space` and `_index` don't support multi-statement transactions. It's only possible to modify these spaces in auto-commit mode (which is a severe limitation we hope to be removed ASAP :)

## Schema Handling in Unpatched SQLite

Schema is persisted in `sqlite_master` table. It's a regular table. It's stored at the fixed location in the database file making it possible to access without the schema.

```sql
CREATE TABLE sqlite_master(
  type TEXT,
  name TEXT,
  tbl_name TEXT,
  rootpage INTEGER,
  sql TEXT
)
```

 * `type` — `table`, `index`, `view` or `trigger`;
 * `name` — entity name;
 * `tbl_name` — the name of the table the entity belongs to;
 * `rootpage` — the location of the corresponding BTree in the database file (for tables and indices);
 * `sql` — SQL statement that created the entity.

Note the `sql` field — instead of designing a serialisation format to persist in-memory schema objects, SQLite designer decided to simply store SQL statement instead and re-parse it at schema load time. Due to this decision, the parser has two modes, determined by `db->init.busy` field.

When initialisation is happening, the parser only builds `Table`-s and `Index`-es and similar objects. Otherwise, in addition to building objects, a VDBE program is generated to perform the requested operation. Typically, multiple routines are invoked in the course of parsing SQL statement. The `db->init.busy` checks are interspersed throughout the parser routines.

Consider the stages in processing `CREATE TABLE xxx` statement.
 1. The text is parsed and VDBE program is generated. Temporary `Table` and 0+  `Index` objects are created and used internally by the parser routines. Those temporary objects are ultimately destroyed when the parser completes it's job.
 2. The in-memory schema isn't updated yet, neither is `sqlite_master` table. Storage for the new table isn't allocated yet.
 3. **VDBE program execution starts.**
 4. BTree-s are allocated.
 5. `sqlite_master` is updated.
 6. `SELECT name, rootpage, sql FROM sqlite_master WHERE tbl_name=='xxx' and type != 'trigger'` fetches back the rows describing the new table.
 7. The same loader that fetches the schema from the database file processes the results and updates the schema. Internally, the parser is invoked again for each row.
 8. The in-memory schema is now updated.
 9. **VDBE execution ends.**

### Bonus Trivia

Multiple entries in `sqlite_master` may be created by a single `CREATE TABLE` statement. Consider

```sql
CREATE TABLE person (id INTEGER PRIMARY KEY, name TEXT UNIQUE)
```

Not only the statement creates a table, but also two indices: the first one to implement `PRIMARY KEY` and the second one to implement `UNIQUE` constraint. The two implicit indices are named `sqlite_autoindex_person_1` and `sqlite_autoindex_person_2`, respectively. The records describing implicit indices in `sqlite_master` have an empty `sql` field. 

If the table is `WITHOUT ROWID`, the data is actually stored in `sqlite_autoindex_person_1` index and a BTree for the table isn't created. In the later case, the entry for `sqlite_autoindex_person_1` is omitted from `sqlite_master` since the root page number is stored in the table entry instead.

There's a schema cookie (an integer) that increments after every schema change. The intention is to notice changes made by another processes (the database file is unlocked when there's no active transactions). When a schema change is detected is is reloaded completely.

## New Design Proposal