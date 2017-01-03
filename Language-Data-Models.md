Based on "The Memory Models That Underlie Programming Languages" and my comments there.

https://news.ycombinator.com/item?id=13293290

### The Models Each Language Uses

- C and C++: typed object graph, COBOL records, homogeneous arrays -- hm this is the fullest model.
- Java: typed object graph + homogeneous arrays (people sort of viewed this as a "wart", but it looks good in retrospect)
- JavaScript: untyped object graph.  ES5 or ES6 added homogeneous arrays!
- Python: untyped object graph only!  Pandas adds homogeneous arrays.  (Values have types, but the composites don't have types)
- Lua: same as Python, but no Pandas
- Perl: same as Python
- R: untyped object graph + homogeneous arrays
- shell: POSIX shell has no model -- just strings.  Bash has half an array type and an associative array type which are sort of like an untyped COBOL records system.
- OCaml: typed object graph.  It might have arrays, but typed linked lists are more central (and same with SML)

### Data Formats

- JSON
- Protocol Buffers.  NOTE: Added both maps and unions (could be mapped to sum types)
- ASDL

## Systems that Persist Data

- SQL: relational model persisted
- File system
- Redis: data sturcture