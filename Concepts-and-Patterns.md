# Unix Shell: Slogans, Fallacies, Concepts, Patterns, and Anti-Patterns

**UNDER CONSTRUCTION**

Things I've **Named**

These are meant to help you understand what the Oil language is about, and how to program in it!

- [[Slogans, Fallacies, and Concepts]]
- [[Patterns and Anti-Patterns]]


## Shell Programming Patterns

- Shell Functions / procs
  - Bernstein Chaining / Chain Loading
  - $0 Dispatch Pattern (sudo, xargs -P, find -exec)
  - "Task file" pattern -- with `runproc`
    - no data dependencies?
    - TODO: *Shell Scripts Are Executable Documentation*
  - Proc-like: argv -> status, and stdin/stdout/stderr
    - command annotations can tame this generality, but we want proc-like
  - Proc as function: stdout is the "return value" (like Elvish).  Return value
    is for errors.
- (Parallel) Task-Row-Result-Column Pattern
  - you can add a column to a table in parallel
- data dependencies: shell vs. make/Ninja
- Versionless Interchange Format
  - lines of text, JSON
  - Oil: QSN, QTT ([[QTSV]])
- Feature Detection, not Version Detection

## Terms

- procs
- "first word" -- external binary, builtin, or proc.  (No alias in Oil)


## Anti-Patterns

- The YAML problem.  The sh-in-{yaml,docker,systemd,chef,vagrant,python} problem.
- Whitespace Joining Antipattern
  - SSH quoting
  - eval builtin
  - echo builtin

