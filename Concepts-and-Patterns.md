# Unix Shell: Slogans, Fallacies, Concepts, Patterns, and Anti-Patterns

**UNDER CONSTRUCTION**

Things I've Named

These are meant to help you understand what the Oil language is about, and how to program in it!

## Slogans

- Shell is **now a good language**
  - *Unix without the 70's style macro processing*
- Oil is our upgrade path from bash to a better language and runtime. (the evolutionary view)
- It's for Python and JavaScript users who avoid shell. (the clean slate view)
- Shell is the language of **heterogeneity** and **diversity** (a mix of languages, evaluation models, devices, operating systems, networks, performance characteristics, etc.)
- Shell is about **ad hoc reuse**.  It's for gluing together things that weren't meant to be glued together.  Oil lets you do this correctly.
- Shell is the language of **process-based concurrency**.  It can use all your cores.
- It's for describing the architecture of distributed systems: **processes** and **ports**.
- Shell is a **"meta-language"** -- in a few senses.  Generating source code in other languages.  Building source code.  Measuring the output of running programs.
- *The shitty language rehabilitation project*: Oil lets you make your "devops sludge" nicer, incrementally.  Old sludge: sh, make, awk, m4.  New sludge: YAML, JSON, Go templates, etc.
- Naming: Oil and metal (big iron).  Plants and animals.
- *A New Jersey Design with an MIT Implementation Style* (Oil is a mix of practical and principled)
- Shell is **where software starts** (because it's the language of user space; it bootstraps the rest of the system; all language package managers use it)
- Unix programming as **woodworking** (jigs are wood, etc.): <https://oilshell.zulipchat.com/#narrow/stream/266575-blog-ideas/topic/Unix.20Programming.20As.20Woodworking>


## Fallacies

- Shell is a bad language.  It used to be, but Oil made it good! :)
- The Python replaces shell fallacy.  It's not either-or.  The unix philosophy is for shell to invoke tools in Python.
- PHP straight-line code fallacy.  However we often **want** this!  We want people to have simple ways of reasoning.
- Fine-grained types are always better (from a code perspective, but not from a systems/architecture perspective)
- Processes are slow fallacy
- Strings are slow fallacy (examples: grep, etc.  I think QTT has advantages over graphs of objects in memory too)
- You can't extend your type system across the network
  - distributed upgrade problem
  - language heterogeneity problem (and "old code" problem)
  - Google felt these scaling limits.  protobufs worked well, to a point

## Concepts

- Perlis-Thompson Principle
  - Shell, Unix kernel, Plan 9, REST, etc.
- String Safety: proper escaping.  (sort of an analogy to memory safety)
- Process Based Concurrency
- Policy vs. Mechanism; Control Plane vs. Data Plane.
  * Shell is about policies and the control plane.
- REPL as a debugger for distributed state (since conventional debuggers don't work)
- Principle of Least Power (from Tim Berners-Lee)
  - this has to do with remote code.  Division between HTML, JavaScript, and CSS.
  - use eggex where possible 

### Implementation Concepts

- Lossless Syntax Tree
- Lexer Modes (for principled parsing)
- Lexing as non-recursive and parsing as recursive
- Coprocesses
  - stateful: headless mode
  - stateless: capers (not implemented yet)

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

