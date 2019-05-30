### What consumes it?

xargs enhancement and awk enhancement.

### What emits it?

- Scripts that scrape coreutils.  `ps` and `ls` are tables.
- our own `find` enhancement.  

### Why not CSV?

A line is not a record in CSV, e.g.

"record
with
spaces",10

is a single record.  This doesn't work well with line-oriented shell tools.

Also, CSV in practice tends to be ill-specified.  (e.g. hardware outputs really broken CSV files.)

### Why not TSV?

Because TSV can't represent arbitrary byte strings, e.g. ones with tabs in them.  It also can't represent `NUL` in ASCII like `'\x00'`, etc.

### Why Single Quotes?

Because JSON uses double quotes, and JSON represents unicode strings.  TSV2 represents byte strings, which can be utf-8 encoded.

