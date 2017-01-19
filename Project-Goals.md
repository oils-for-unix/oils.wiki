
### High level Goals

Design a modern Unix shell that can do everything bash/zsh/etc. can do, and more:

- System Administration -- Building Linux distributions.  Startup scripts, configure and build scripts.
- Distributed Computing -- Building containers, specifying remote jobs.  Feedback and Monitoring.
  - Performance measurement
  - Security testing
- Scientific Computing -- heterogeneous "big data" and small data pipelines.  The language should scale down as well as scale up, i.e. low startup latency for small jobs.  Incorporate features of "workflow languages" and systems in the MapReduce family.
- Interactive Computing -- a general purpose REPL.  May hook into Jupyter at first.

### Oil Language Design Goals

- Easy upgrade path from bash, the most popular shell in the world.  To do this, I've written a [very compatible bash parser][bash-parser], which will allow automatic conversion of bash (osh) to oil.  So the language has a different syntax and a superset of bash semantics.

- Treat the shell as a real programming language.  Example: Completion functions in bash are fairly difficult have a bad API involving globals.  It should feel more like writing completion in Python or JavaScript.
  - selected influences: Python, R, Ruby, Perl 6, Lua (API), ML, C and C++.  Power Shell.

- Reduce language cacophony in shell programming.  Example: combine [shell, awk, and make](http://oilshell.org/blog/2016/11/13.html).
  - Also combine tools like find (which has its own expression parser and starts processes), and xargs/GNU parallel, 
    which both start processes.  GNU parallel is actually mentioned in the bash manual.

- Quality implementation: proper error messages like Clang/Swift.  [Static Parsing](http://www.oilshell.org/blog/2016/10/22.html).

[bash-parser]: http://www.oilshell.org/blog/2016/11/09.html

### Longer Term Goals

- Expose our toolkit for little languages -- lexing, parsing, AST representation, etc.  So that other languages can be built in the same way.
- Metaprogramming with ASTs as first class data structures.

