# Goals

* Detect tables and indexes BLOAT
* Show stats about ANALYZE activity
* Provide facilities to fix BLOAT (VACCUM FULL, CLUSTER, REINDEX, ANALYZE, etc..)
* Tables and indexes volume overviews: heap size, heap BLOAT size, TOAST size, etc..
* Detect unused and duplicated indexes

# Pages

## Databases list

The first page would list databases and show stats grouped by schema name.

```console
=========================================================================================
MyDB    Size: XXXMB

 schema |  size  | n_table | table_size | table_bloat | n_index | index_size | index_bloat
--------+--------+---------+------------+-------------+---------+------------+-------------
 public | XXXGB  | XX      | XXXGB      | XX%         | X       | XXXGB      | XX%
--------+--------+---------+------------+-------------+---------+------------+-------------
 bench  | XXXGB  | XX      | XXXGB      | XX%         | X       | XXXGB      | XX%

=========================================================================================
MyDB2    Size: XXXMB

 schema |  size  | n_table | table_size | table_bloat | n_index | index_size | index_bloat
--------+--------+---------+------------+-------------+---------+------------+-------------
 public | XXXGB  | XX      | XXXGB      | XX%         | X       | XXXGB      | XX%
```

## Tables and indexes list by schema

This page would list tables and indexes by schema

```console
=========================================================================================
MyDB / public    Size: XXXMB

Tables:
  name  |  size  | toast_size | bloat_size | bloat | n_index | index_size | index_bloat | tbs
--------+--------+------------+------------+-------+---------+------------+-------------+------------
 table1 | XXXMB  | XXXMB      | XXXMB      | XX%   | X       | XXXMB      | XX%         | tablespace1
--------+--------+------------+------------+-------+---------+------------+-------------+------------
 table2 | XXXMB  | XXXMB      | XXXMB      | XX%   | X       | XXXMB      | XX%         | tablespace1

Indexes:
  name  |  table  |  size  | type  | bloat_size | bloat | scans |     tbs     | definition
--------+---------+--------+-------+------------+-------+-------+-------------+------------------------
 idx_t1 | table1  | XXXMB  | BTREE | XXXMB      | XX%   | X     | tablespace1 | CREATE INDEX idx_t1 ...
--------+---------+--------+-------+------------+-------+-------+-------------+------------------------
 idx_t2 | table2  | XXXMB  | GIST  | XXXMB      | XX%   | X     | tablespace1 | CREATE INDEX idx_t2 ...
```

## Table details

```console
=========================================================================================
MyDB / public / table1

Heap size:  XXXMB                  Heap BLOAT:  XXXMB
Index size: XXXMB                  Index BLOAT: XXXMB
TOAST size: XXXMB                   fillfactor: XX%

Last ANALYZE:      YYYY-MM-DD hh:mm:ss+TZ
Last auto-ANALYZE: YYYY-MM-DD hh:mm:ss+TZ
Last VACUUM:       YYYY-MM-DD hh:mm:ss+TZ
Last auto-VACUUM:  YYYY-MM-DD hh:mm:ss+TZ

   +---------+    +--------+
   | ANALYZE |    | VACUUM |
   +---------+    +--------+

Indexes:
  name  |  size  | type  | bloat_size | bloat | scans |     tbs     | reindex | definition
--------+--------+-------+------------+-------+-------+-------------+---------+------------------------
 idx_t1 | XXXMB  | BTREE | XXXMB      | XX%   | X     | tablespace1 | REINDEX | CREATE INDEX idx_t1 ...
--------+--------+-------+------------+-------+-------+-------------+---------+------------------------
 idx_t2 | XXXMB  | GIST  | XXXMB      | XX%   | X     | tablespace1 | REINDEX | CREATE INDEX idx_t2 ...
```