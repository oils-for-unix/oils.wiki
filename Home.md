Welcome to the oil wiki!

[[Project Goals]] 

[[External Resources|ExternalResources]] -- External Resources on Unix shells, programming language design, and implementation

[[Interactive Shell]] -- Ideas about the interactive shell and possibly graphical shell.

## Shell Problems

[[Shell Security Problems]]

## Oil Dev

[[Git Tips|GitTips]] -- Patterns for using Git on this project.

[[Contributing]]


## Programming Language Implementation

[[Parsing Case Studies|ParsingCaseStudies]] -- What algorithms and tools do production-quality languages use for parsing?

[[Bootstrapping Case Studies|BootstrappingCaseStudies]] -- How are languages bootstrapped?

[[Lossless Syntax Tree Pattern]]

## Programming Language Design

[[Language Data Models]]

[[Language Design and Theory of Computation]]

## Oil Language Design

Blog planning:

- Leadup: syntactic puns.  List a bunch of examples.
- Recap: 
  - shell the good parts.
  - Shell the bad parts (everyone agreed on this.)
- There is no more room to add features to shell: bash 4.4.  The Literal Anti-Pattern.
- Important point: oil seems like a CoffeeScript-style project, except that we're actually implementing
  an interpreter too, not just "transpiling" to another language.  And it's true that one of the goals is to make
  the syntax nicer.  Syntax matters.  You wouldn't write shell in Python.
  - But the more important point is that we are adding new features to shell.
  - Surprisingly few people have questioned oil, but I might as well address this head on: Why?

- Why add tables to Oil?  Because the output of "ls" and "ps" are both tables.
- Why add ADTs to Oil?  Because we want to actually parse things rather than relying on regexes and macro processing.  Sometimes that approach is good enough, but sometimes it isn't.
  - Related: [[Oil and the R Language]]
* Why Awk?  Because once you add hash tables and regexes to shell, which bash/zsh have already done, then it's almost an Awk already.  The only difference is the implicit outer loop of awk (for each file, for each line, for each field).
* Why Make?  Because 90% of the lines in a Makefile are either variable assignments or **literal** shell.

[[Metaprogramming]]



## Programming Patterns

[[Exhaustive Test Suite]]

[[Language Subsets]]

## Blog Post Ideas

* Other languages: Clang AST, TypeScript external visitors with "switch", TableGen language in LLVM, sh/awk/C code gen in most shells.




