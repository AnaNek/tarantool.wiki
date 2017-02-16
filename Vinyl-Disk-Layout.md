Tarantool 1.7.4 has the following disk layout:

```
├── <wal_dir>
    ├── 00000000000000000000.xlog
    ├── 00000000000000000047.xlog
    ├── 00000000000000000050.xlog
    ├── <wal_lsn>.xlog
    ├── 00000000000000000000.mlog
    ├── 00000000000000000000.msnap
    ├── 00000000000000000050.mlog
    ├── 00000000000000000050.msnap
    ├── <checkpoint_lsn>.mlog
    └── <checkpoint_lsn>.msnap

├── <memtx_dir>
    ├── 00000000000000000000.snap
    ├── 00000000000000000050.snap
    └── <checkpoint_lsn>.snap

├── <vinyl_dir>
    └── 512 <!-- space_id
        ├── 0 <!-- primary key
        |    ├── 00000000000000000000.index
        |    ├── 00000000000000000000.run
        |    ├── 00000000000000000055.index
        |    ├── 00000000000000000055.run
        |    ├── <dump_lsn>.index
        |    └── <dump_lsn>.run
        ├── 1 <!-- secondary index
        |    ├── 00000000000000000000.index
        |    ├── 00000000000000000000.run
        |    ├── 00000000000000000032.index
        |    ├── 00000000000000000032.run
        |    ├── <dump_lsn>.index
        |    └── <dump_lsn>.run
```

* `.xlog` - write-ahead-log (common for all storage engines).
* `.snap` - consistent snapshot of all tuples from all Memtx spaces.
* `.run` - consistent snapshot of all tuples from a Vinyl range, like SST in LevelDB terminology. Contains tuples ordered by the key definition and grouped by pages.
* `.index` - contains the index of all pages in corresponding `.run` file and general information about this run.
* `.mlog` - physical journal of all operations with `.run` and `.index` files. `.xlog`, `.snap`, `.index` files will be stored in this journal in the future versions of Tarantool.
* `.msnap` - consistent snapshot of `.mlog` journal.

## The .index file

Current format:

```
INDEX
0.13
Server: 39887eac-7447-4d74-bd54-485484b9887a
VClock: {}

<!-- end of the text header -->
<FIXHEADER>
<row_info>
<FIXHEADER>
<page_info>
...
<FIXHEADER>
<page_info>
<EOF>
```

Proposed format:

```
INDEX
Version: 1.7.4
Server: 39887eac-7447-4d74-bd54-485484b9887a

<!-- end of the text header -->
<FIXHEADER>
<run_info>
<FIXHEADER>
<page_info>
...
<FIXHEADER>
<page_info>
<EOF>
```

The new versions adds `Version: 1.7.4` field into the text header instead of `v13`. The new version also removes empty doesn't store empty `VClock:` key.

### run_info

**run_info** is a xrow which contains general information about a Vinyl's run.

Current format:

- xrow header: map
  - **IPROTO_REQUEST_TYPE**: **IPROTO_REPLACE**
  - **IPROTO_LSN**: unsigned = run_info->min_lsn
- xrow body: map
     - **IPROTO_TUPLE**: array
         - 0: map:
            - **VY_RUN_MIN_LSN**: unsigned = run_info->min_lsn
            - **VY_RUN_MAX_LSN**: unsinged = run_info->max_lsn
            - **VY_RUN_PAGE_COUNT**: unsinged = run_info->cou
            - **VY_RUN_BLOOM**: map
               - **VY_RUN_BLOOM_TABLE_SIZE**: unsinged
               - **VY_RUN_BLOOM_HASH_COUNT**: unsinged
               - **VY_RUN_BLOOM_VERSION**: unsinged
               - **VY_RUN_BLOOM_TABLE**: raw

Proposed format:

- xrow header: map
  - **IPROTO_REQUEST_TYPE**:  **VY_RUN_INFO**
- xrow body: map
    - **VY_RUN_MIN_LSN**: unsigned = run_info->min_lsn
    - **VY_RUN_MAX_LSN**: unsinged = run_info->max_lsn
    - **VY_RUN_PAGE_COUNT**: unsinged = run_info->count
    - **VY_RUN_BLOOM**: array
        0: unsigned = bloom->table_size
        1: unsigned = bloom->hash_count
        2: raw = raw bloom filter table in bigindian format

The new format  removes `map in a map in an array in a map` over-engineering.

### page_info

**page_info** is a xrow which contains information about a page in `.run` file.

Current format:

- xrow header: map
  - **IPROTO_REQUEST_TYPE**: **IPROTO_REPLACE**
- xrow body: map
     - **IPROTO_TUPLE**: array
       - 0: unsigned = page_info->offset;
       - 1: unsigned = page_info->size;
       - 2: map:
          - **VY_PAGE_REQUEST_COUNT**: unsigned = page_info->request_count
          - **VY_PAGE_MIN_KEY**: array
          - **VY_PAGE_DATA_SIZE**: unsigned
          - **VY_PAGE_ROW_INDEX_OFFSET**: unsigned

Proposed format:

- xrow header: map
  - **IPROTO_REQUEST_TYPE**: **VY_PAGE_INFO**
- xrow body: map
   - **VY_PAGE_OFFSET**: unsigned =  page_info->offset;
   - **VY_PAGE_SIZE**: unsigned =  page_info->size;
   - **VY_PAGE_UNPACKED_SIZE**: unsigned =  page_info->unpacked_size;
   - **VY_PAGE_REQUEST_COUNT**: unsigned = page_info->request_count
   - **VY_PAGE_MIN_KEY**: array
   - **VY_PAGE_DATA_SIZE**: unsigned
   - **VY_PAGE_INDEX_OFFSET**: unsigned <!-- an offset to row index, see below

## The .run file

Current format:

```
RUN
0.13
Server: 39887eac-7447-4d74-bd54-485484b9887a
VClock: {}

<FIXHEADER> <!-- a page
<stmt>
..
<stmt>
<page_index>
...
<FIXHEADER>
<stmt>
..
<stmt>
<page_index>
<EOF>
```

Proposed format:

```
RUN
Version: 1.7.4
Server: 39887eac-7447-4d74-bd54-485484b9887a

<FIXHEADER> <!-- a page
<stmt>
..
<stmt>
<page_index>
...
<FIXHEADER>
<stmt>
..
<stmt>
<page_index>
<EOF>
```

### stmt

**stmt** is a xrow which contains a single database operation in the format similar to WAL.

Current format:

- xrow header: map
  - **IPROTO_REQUEST_TYPE**: **IPROTO_REPLACE|IPROTO_UPSERT|IPROTO_DELETE**
- xrow body: map
  - **IPROTO_SPACE_ID**: unsigned = key_def->space_id;
  - **IPROTO_INDEX_ID**: unsigned = key_def->id;
  - **IPROTO_TUPLE**: array -- REPLACE or UPSERT
  - **IPROTO_KEY**: array -- DELETE only
  - **IPROTO_OPS**: array -- UPSERT only

Proposed format:

- xrow header: map
  - **IPROTO_REQUEST_TYPE**: **IPROTO_REPLACE|UPSERT|DELETE**
- xrow body: map
  - **IPROTO_TUPLE**: array -- for REPLACE or UPSERT
  - **IPROTO_KEY**: array -- for DELETE only
  - **IPROTO_OPS**: array -- for UPSERT only

The new format removes space_id and index_id to reduce the overhead.

### row_index

**page_index** - page index is a xrow which contains offsets for the current Vinyl page.

Current format:

- xrow header: map
  - **IPROTO_REQUEST_TYPE**: **IPROTO_REPLACE**
- xrow body: map
    - **IPROTO_TUPLE**: array
       - 0: raw = row index in big endian

Proposed format:

- xrow header: map
  - **IPROTO_REQUEST_TYPE**: **VY_PAGE_ROW_INDEX**
- xrow body: raw = row index in big endian

## The .mlog file

Current format:

```
VYMETA
v13
Server: 39887eac-7447-4d74-bd54-485484b9887a

<FIXHEADER>
<mlog_record>
...
<FIXHEADER>
<mlog_record>
<EOF>
```

Proposed format:

```
MLOG
Version: 1.7.4
Server: 39887eac-7447-4d74-bd54-485484b9887a

<FIXHEADER>
<mlog_record>
...
<FIXHEADER>
<mlog_record>
<EOF>
```

### log_record

Current format:

- xrow header: map
  - **IPROTO_REQUEST_TYPE**: **IPROTO_INSERT**
- xrow body: map
     - **IPROTO_TUPLE**: array
       - 0: unsigned = record->type;
       - 1: map:
         - **VY_LOG_KEY_INDEX_ID**: unsigned = record->index_id
         - **VY_LOG_KEY_RANGE_ID**: unsigned = record->range_id
         - **VY_LOG_KEY_RUN_ID**: unsigned = record->run_id
         - **VY_LOG_KEY_RANGE_BEGIN**: tuple
         - **VY_LOG_KEY_RANGE_END**: tuple

Proposed format:

- xrow header: map
  - **IPROTO_REQUEST_TYPE**: unsigned = record->type
- xrow body: map
  - **VY_MLOG_ENGINE**: string = engine->name <!-- reserved
  - **VY_MLOG_PATH**: unsigned = record->path <!-- a relative path to the file
  - **VY_MLOG_RUN_ID**: unsigned = record->run_id
  - **VY_MLOG_SPACE_ID**: unsigned = record->space_id
  - **VY_MLOG_INDEX_ID**: unsigned = record->index_id
  - **VY_MLOG_RANGE_ID**: unsigned = record->range_id
  - **VY_MLOG_RANGE_BEGIN**: array
  - **VY_MLOG_RANGE_END**: array

## The .msnap file

Similar to `.mlog` file, but replace "MLOG" with "MSNAP" in the text header.