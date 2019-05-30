Up: [[Structured Data in Oil]]

### Very Short Description

- TSV2

### What consumes it?

Oil's xargs "dialect" and awk "dialect".

- It provides awk with named columns instead of `$1 $2 $3`.
- It provides awk with *types*.
- It provides xargs with `rows`, rather than faking it with `-n 4` for a row of 4 items.
  - xargs can similarly use the names.  We could provide some alternative to the `-I {}` string.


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

### Is it compatible with TSV?

Strictly speaking, no.  Hence the "major version number bump".  However:

- A TSV2 reader can always read a TSV file correctly.  Spaces are allowed in raw TSV2 fields, even though a more canonical representation is:
  - `'spaces and single quotes'<TAB>'another field'`, rather than
  - `no single quotes<TAB>another field`.
- If a TSV reader consumes a TSV2 file, then it will "work", except some fields may have leading `'` characters.  This only happens for "unprintable" characters and tabs, so in the common case there are NO corrections necessary.

### Canonicalization

- The TSV2 file is valid UTF-8.
  - `NUL` bytes are written `'\x00`` (only allow `\xAB` in `bytes` columns?)
- `'fields with spaces have single quotes'` -- this makes TSV readers less likely to work on TSV2 files, but that's OK.  You have the option to emit non-canonical TSV2.


### Links

- [uxy](https://github.com/sustrik/uxy), very similar, and scrapes existing tools.  [Discussed on lobste.rs](https://lobste.rs/s/k10sfa/why_did_i_write_my_programming_projects).  `align` and `trim` are useful.



