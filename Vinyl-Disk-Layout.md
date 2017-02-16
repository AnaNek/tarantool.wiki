# INDEX FILE

* INDEX 0.13 text header
* fixheader
  - row_info
* fixheader
  - row_info
* fixheader
  - row_info
* ...

## run_info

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

- xrow: header
  - **IPROTO_REQUEST_TYPE**:  **VY_RUN_INFO**
- xrow body: map
    - **VY_RUN_MIN_LSN**: unsigned = run_info->min_lsn
    - **VY_RUN_MAX_LSN**: unsinged = run_info->max_lsn
    - **VY_RUN_PAGE_COUNT**: unsinged = run_info->count
    - **VY_RUN_BLOOM_TABLE_SIZE**: unsinged
    - **VY_RUN_BLOOM_HASH_COUNT**: unsinged
    - **VY_RUN_BLOOM_VERSION**: unsinged
    - **VY_RUN_BLOOM_TABLE**: raw

## page_info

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
   - **VY_PAGE_ROW_INDEX_OFFSET**: unsigned

# RUN FILE

* RUN 0.13 text header
* fixheader
   - stmt
   - ...
   - stmt
   - row_header
* fixheader
   - stmt
   - ...
   - stmt
   - row_header
* ...

## stmt

Current format:

- xrow header: map
  - **IPROTO_REQUEST_TYPE**: **IPROTO_REPLACE|IPROTO_UPSERT|IPROTO_DELETE**
- xrow body: map
     - **IPROTO_SPACE_ID**: unsigned = key_def->space_id;
     - **IPROTO_INDEX_ID**: unsigned = key_def->id;
     - **IPROTO_TUPLE**: array -- for REPLACE or UPSERT
     - **IPROTO_KEY**: array -- for DELETE only
     - **IPROTO_OPS**: array -- for UPSERT only

Proposed format:

- xrow header: map
    - **IPROTO_REQUEST_TYPE**: **IPROTO_REPLACE|UPSERT|DELETE**
- xrow body: map
    - **IPROTO_TUPLE**: array -- for REPLACE or UPSERT
    - **IPROTO_KEY**: array -- for DELETE only
    - **IPROTO_OPS**: array -- for UPSERT only

(remove space_id and index_id to save space)

## row_index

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

# VYMETA FILE

* VYMETA 0.13 text header
* fixheader
  - log_record
* fixheader
  - log_record
* fixheader
  - log_record
* ...

# log_record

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
  - **IPROTO_REQUEST_TYPE**: **VY_META**
  - **VY_META_EVENT**: record->type;
- xrow body: map
  - **VY_META_INDEX_ID**: unsigned = record->index_id
  - **VY_META_RANGE_ID**: unsigned = record->range_id
  - **VY_META_RUN_ID**: unsigned = record->run_id
  - **VY_META_RANGE_BEGIN**: tuple
  - **VY_META_RANGE_END**: tuple