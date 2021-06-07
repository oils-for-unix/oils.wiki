Things I've Named


- Patterns
  - Shell Functions / procs
    - Bernstein Chaining / Chain Loading
    - $0 Dispatch Pattern (sudo, xargs -P, find -exec)
    - "Task file" pattern -- with `runproc`
    - Proc-like: argv -> status, and stdin/stdout/stderr
      - command annotations can tame this generality, but we want proc-like
  - Table-Map-Concat Pattern
    - you can add a column to a table in parallel
  - data dependencies: shell vs. make/Ninja
  - Versionless Interchange Format
    - lines of text, JSON
    - Oil: QSN, QTT ([[QTSV]])
  - Feature Detection, not Version Detection
- Perlis-Thompson Principle
  - Shell, Unix kernel, Plan 9, REST, etc.
- Implementation
  - Lossless Syntax Tree
  - Lexer Modes (for principled parsing)
  - Lexing as non-recursive and parsing as recursive
  - Coprocesses
    - stateful: headless mode
    - stateless: capers (not implemented yet)


