# Resources on Unix Shells, Programming Language Design, and Implementation

Related: [[Unifying Make and Shell]]

[[Shell Libraries]]

## Active Alternative Shell Languages

[[Fish Shell|https://fishshell.com/]] -- Probably the most popular non-POSIX shell.  Focused on the interactive use case, but also has a new programming language.  Written in C++.

[[Ion Shell|https://github.com/redox-os/ion]] -- Part of Redox OS, written in Rust.  So far it looks like a fairly conservative design -- a cleaned-up version of shell, similar to Oil.  But it doesn't have the goal of bash compatibility.

[[Oh Shell|https://github.com/michaelmacinnis/oh]] -- Goal: combine good programming features and an interactive shell. Influenced by Lisp, has prototypical inheritance, CSP with channels and threads.

Oh is a new implementation of the Choc Shell in Go.  This [2010 master's thesis](https://curve.carleton.ca/system/files/etd/fcdff6c2-8e1e-49a3-8773-e524c4960d96/etd_pdf/728a5a85a446693b96be60aeb50ee505/macinnis-chocacommandandprogramminglanguage.pdf) (PDF, 182 pages) has a great historical overview of shells and a motivation for putting programming language features in a shell.

[[NGS|https://ngs-lang.org/]] ([[Blog by Ilya Sher|https://ilya-sher.org/category/ngs/]]) -- Next Generation Unix Shell.  Modern programming language built ground up for Ops tasks.  Written in C.

[[Elvish|https://github.com/elves/elvish]] -- Goal: shell as a real programming language; structured data like lists and maps.  Relies on lambdas for e.g. control structures.  Extends output capture and pipelines to support structured data.  Non-POSIX syntax, but generally looks familiar to POSIX shell users (barewords as strings, prefix syntax, etc.).  Interactive shell enhancements.  Written in Go.

[[Murex|https://github.com/lmorg/murex]] -- *Murex is a cross-platform shell like Bash but with greater emphasis on writing safe shell scripts and powerful one-liners while maintaining readability.*  Written in Go.  [[Syntax Guide|https://github.com/lmorg/murex/blob/master/docs/GUIDE.syntax.md]].

[[Neugram|https://github.com/neugram/ng/blob/master/docs/shell.md]] -- there is a command language with `$$`, but the control flow looks like Go rather than shell.  Pipes?

[liljencrantz/crush](https://github.com/liljencrantz/crush) -- *an attempt to make a traditional command line shell that is also a modern programming language. It has the features one would expect from a modern programming language like a type system, closures and lexical scoping, but with a syntax geared toward both batch and interactive shell usage.*  Written in Rust.  (from the original author of fish)

[[ABS Language|https://github.com/abs-lang/abs]] ([abs-lang.org](https://www.abs-lang.org/))-- *ABS is a scripting language that works best when you're scripting on your terminal. It tries to combine the elegance of languages such as Python, or Ruby, to the convenience of Bash.*  Written in Go.

[[Shell++|https://github.com/alexst07/shell-plus-plus]]  *I wanted a language that runs shell commands like Bash, and manipulate data structure with the ease of Python, I searched, but I did not find any that met my requirements, so I decided to use my free time to create one.*  Written in C++.  (clean code!)

[[Mash Shell|http://mash-shell.org/]] ([[Github|https://github.com/mdr/mash]]) -- An object shell.  Dealing with structured data.  Written in Scala.  See [[Command vs Expression Mode]]

[[Another Mash Shell|http://web.mit.edu/~svalente/src/mash/mash.html]] -- *Mash is the "Make Shell." It is a simple scripting language used to build programs (and other files) from source files.*  No source code?

[[dgsh - Directed Graph Shell|https://www.spinellis.gr/sw/dgsh/]] -- A fork of bash which supports "multipipes" and blocks!

[[PowerShell|https://github.com/PowerShell/PowerShell]] -- Microsoft's shell that deals with structured data, and has "workflows".  Even works on Unix.  Depends on a big VM.  850K lines of C# code.

[[Shill|http://shill.seas.harvard.edu/]] -- *Scripting with Least Privilege*.  Built on Racket, but it appears to be making its way from research into production?  The language looks more like JavaScript than a shell.

[[execline|http://skarnet.org/software/execline/]] -- execline is a — _**non-interactive**_ — scripting language, like sh ; but its syntax is quite different from a traditional shell syntax. The `execlineb` program is meant to be used as an interpreter for a text file; the other commands are essentially useful inside an execlineb script.

[[Ergonomica|https://github.com/ergonomica/ergonomica]] -- A shell written in Python using some libraries like python-prompt-toolkit.  I'm including it in this section rather than grouping it with `xonsh` below because it appears to have its own language.  It has map and filter, not sure about other constructs.

[[Batsh|https://github.com/BYVoid/Batsh]] -- *A language that compiles to Bash and Windows Batch*.  Written in OCaml.  Not that active.  Looks a bit like JavaScript, i.e. not a shell-like syntax.

[[nushell|https://github.com/nushell/nushell]] -- Focused on pipes and tabular data (compare with [[Structured Data in Oil]]).  ls and ps are a table.  Not POSIX compatible, and it's not clear if it's Turing-complete.  Initiated and first released in 2019.  Written in Rust with async/await.  Uses many Rust libraries for JSON, YAML, TOML, etc. 

[Magritte](https://github.com/prg-titech/magritte) -- *[Magritte is] a general-purpose language that is viable as a shell scripting language.  Like shells, it manages concurrent processes which are composed [... with pipes]. Unlike traditional pipes, Magritte pipes can process rich values.  [The language has] features such as data structures and lambda functions with lexical scope, as well as systems for automatic process cleanup and error handling. The syntax is  designed for command-line usability.  This work presents an implementation, along with a proposed method of integration with a POSIX system.* ([72-page thesis](http://files.jneen.net/academic/thesis.pdf))

[Crush](https://github.com/liljencrantz/crush/) -- *an attempt to make a command line shell that is also a powerful modern programming language*.  Written in Rust.  By the original author of the fish shell.

[Marcel](https://github.com/geophile/marcel) (<https://www.marceltheshell.org/>) -- *The main idea is to rely on piping as the primary means of composition, as with any Unix or Linux shell. However, instead of passing strings from one command to the next, marcel passes Python values: builtin types such as lists, tuples, strings, and numbers; but also objects representing files and processes.*  Written in Python.

[Atom](https://github.com/adam-mcdaniel/atom) -- *Bash scripting needs to be outlawed*.  Written in Rust.

#### Active / New POSIX Shells

[Gash](https://savannah.nongnu.org/projects/gash) -- Part of the Guix project.  *Gash is a POSIX-compatible shell written in Guile Scheme.  It provides both the shell interface, as well as a Guile library for parsing shell scripts. Gash is designed to bootstrap Bash as part of the Guix bootstrap process.  We are planning to develop Gash into a general-purpose shell and tool for building interfaces between Scheme and the shell.*

[mrsh](https://mrsh.sh/) --  *A minimal POSIX shell*, which is structured as a library and a /bin/sh that consumes it*.  Written in C99.


#### Dormant/Historical

[[Bish|https://github.com/tdenniston/bish]] -- *Bish is a lightweight language created to bring shell scripting into the 21st century. It gives programmers the comfort of modern syntax but compiles to Bash*.  Written in C++.  Looks more like JavaScript than a shell though.

[[shok|http://shok.io/]] ([[Github|https://github.com/nfomon/shok]]) -- Cross-platform shell, appears to be dormant as of 2014.  [[Hacker News Thread|https://news.ycombinator.com/item?id=6978496]].  Written in C++ (with Boost), and some Python.

[[es shell|https://wryun.github.io/es-shell/]] -- "A shell with higher order functions".  Based on Lisp and has garbage collection.  Influenced by the rc shell.

[[rc shell|https://scholar.google.com/scholar?cluster=8039020473461085552]] -- The Plan 9 Shell.  No word splitting.  Feature set is very similar to Bourne shell or bash, but the syntax is entirely different.  "Nobody really knows what the Bourne shell's grammar is".

[[v6 shell|https://github.com/JNeitzel/v6shell]] -- *Osh(1) is an enhanced, backward-compatible port of the Sixth Edition Thompson shell.*

[[PLASH Shell|http://www.cs.jhu.edu/~seaborn/plash/html/]] -- Principle of Least Authority Shell.  Very interesting!  Would be nice to take some lessons from this.

[[Inferno mash shell|http://www.vitanuova.com/inferno/man/1/mash.html]] -- with [[builtin make functionality|http://www.vitanuova.com/inferno/man/1/mash-make.html]]


### Distributed Shells

[[DSH / Dancer's Shell|https://www.netfort.gr.jp/~dancer/software/dsh.html.en]] -- circa 2003, doesn't seem active.  ''dsh is an implementation of a wrapper for executing multiple remote shell (rsh/remsh/ssh) commands. rsh/remsh/ssh are wrappers for executing shell (ksh/bash/zsh/tcsh/sh .. etc... ) on remote hosts.''



## Shell parsers

[[ShellCheck|https://github.com/koalaman/shellcheck]] -- Written in Haskell, using the parser combinator style.  (No seperate lexer).

[[shfmt|https://github.com/mvdan/sh]] -- Shell auto-formatter like `gofmt`, written in Go.

[[sh-parser|https://github.com/jirutka/sh-parser]] -- parsing POSIX shell with Lua's LPEG

[[morbig|https://github.com/colis-anr/morbig]] -- from Colis project, parsing POSIX shell, [[FOSDEM Talk|https://fosdem.org/2018/schedule/event/code_parsing_posix_s_hell/]].  `alias` makes parsing undecidable too!

[[https://github.com/idank/bashlex]] -- *bashlex is a Python port of the parser used internally by GNU bash.  For the most part it's transliterated from C ... I wrote this library for another project of mine, explainshell which needed a new parsing backend to support complex constructs such as process/command substitutions.*

[tree-sitter-bash](https://github.com/tree-sitter/tree-sitter-bash) -- grammar.js is 512 lines?  There's also C++ code?
  - for [bash-language-server](https://github.com/mads-hartmann/bash-language-server])

## Academic Projects

- The Colis/Morbig project above
- [Smoosh: The Symbolic, Mechanized, Observable, Operational Shell](http://shell.cs.pomona.edu/) - Formalizing POSIX shell.  Implementation in OCaml.

## Interesting Shell Libraries

[[modernish|https://github.com/modernish/modernish]] -- Looks very ambitious, still need to understand it!

## Awk/Sed-Like Languages

[[Tab Language|https://tkatchev.bitbucket.io/tab/]] -- An interesting statically-typed, non Turing complete language that apparently fills the niche of Awk.  Written in C++.

[[Miller|http://johnkerl.org/miller/doc/index.html]] ([[Language Reference|http://johnkerl.org/miller/doc/reference.html]]) -- *Miller is like awk, sed, cut, join, and sort for name-indexed data such as CSV, TSV, and tabular JSON.*  Written in C.

[[TXR|http://nongnu.org/txr/]] -- *TXR is a pragmatic, convenient tool ready to take on your daily hacking challenges with its dual personality: its whole-document pattern matching and extraction language for scraping information from arbitrary text sources, and its powerful data-processing language to slice through problems like a hot knife through butter. Many tasks can be accomplished with TXR "one liners" directly from your system prompt.*  There is a TXR Lisp and then it is embedded in a pattern language.  Sort of like the reverse of a template language?

[[jq|https://stedolan.github.io/jq/]] -- *jq is like sed for JSON data - you can use it to slice and filter and map and transform structured data with the same ease that sed, awk, grep and friends let you play with text.*  Written in C.

#### Dormant

[[r17|http://www.rseventeen.com/]] ([[Github|https://github.com/matthewnourse/r17]], written in C++) -- *A flexible, scalable, relational data mining language*.  No releases since 2013.
   - *r17's syntax is a cross between UNIX shell and SQL.*
   - *Built-in concurrency, including cross-machine concurrency.*
   - *Strong type checking at stream-header-read time.*

[[streem|https://github.com/matz/streem]] (by Matz, creator of Ruby, written in C with yacc grammar) -- *Streem is a stream based concurrent scripting language. It is based on a programming model similar to the shell, with influences from Ruby, Erlang, and other functional programming languages.*

## Interactive Shells

This section is for shells which are only interactive -- they do not define a new syntax for programming, i.e. they borrow the syntax from another language or combination of languages.

[[xonsh|http://xon.sh/index.html]] -- *Xonsh is a Python-ish, BASHwards-looking shell language and command prompt. The language is a superset of Python 3.4+ with additional shell primitives that you are used to from Bash and IPython*.  This is focused on the interactive use case, and isn't its own programming language.  It's written in Python and exposes Python to the user.

[[tako|https://takoshell.org/]] -- Fork of xonsh.

[[xiki|http://xiki.org/]] -- xsh tries to bring the wiki structure to the command line. *Type Ctrl+X in your favorite shell (bash or zsh etc), and youll expand the command in xsh (Xiki Shell). Then you can type to filter down the output. No need to pipe to grep. Xiki runs in your text editor, so everything is editable text. Type commands anywhere. Edit the output. (Vs. typing commands at the bottom, and read-only output.) Intermix menus, headings, bullet points, wherever you want. Xiki == executable wiki.* - Written in ruby.

## Internal Shell DSLs in Various Languages

Every language seems to have an internal DSL for shell commands.  This approach is probably OK for small things, but I haven't seen it in the wild in major pieces of software.

[[EShell in Emacs Lisp|https://www.gnu.org/software/emacs/manual/eshell.html]] -- A bash-like shell embedded in Emacs.  [[Example Syntax|https://www.emacswiki.org/emacs/EshellForLoop]], [[Mastering EShell|https://www.masteringemacs.org/article/complete-guide-mastering-eshell]].

[[plumbum in Python|https://github.com/tomerfiliba/plumbum]]  -- *The motto of the library is "Never write shell scripts again", and thus it attempts to mimic the shell syntax ("shell combinators") where it makes sense, while keeping it all Pythonic and cross-platform.*

[python-mario](https://github.com/python-mario/mario) -- *Have you ever wanted to use Python functions directly in your Unix shell? Mario can read and write csv, json, and yaml; traverse trees, and even do xpath queries. Plus, it supports async commands right out of the box.*.  This looks a bit like `perl -e` for Python.  That is, you're using Python from shell, not embedding shell-like code inside Python.

[[sh in Python|https://amoffat.github.io/sh/]] -- *sh is a full-fledged subprocess replacement for [multiple Python versions] that allows you to call any program as if it were a function*.  I wouldn't call this a shell because it doesn't support pipelines and such, but it's an example of programmers preferring the syntax of their language to the syntax of Unix shell.

[[pysh|http://pysh.sourceforge.net/]] -- Dormant project where the author encountered problems in the approach of embedding shell in another language.

[[Shell in Ruby|http://ruby-doc.org/stdlib-2.3.3/libdoc/shell/rdoc/Shell.html]] -- *It provides users the ability to execute commands with filters and pipes, like sh/csh by using native facilities of Ruby.*  This is in the standard library?

[[psh in Perl|https://gnp.github.io/psh/]] -- *Perl Shell (psh) combines aspects of bash and other shells with the power of Perl scripting*.  This one is notable because Perl has a heavy influence from shell, sed, and awk.  It appears it's still not close enough.

[[scsh in Scheme|https://scsh.net/]] -- *Scsh has two main components: a process notation for running programs and setting up pipelines and redirections, and a complete syscall library for low-level access to the operating system*.  Oil also aims to have a complete syscall library.

[[inferior-shell in Common Lisp|http://quickdocs.org/inferior-shell/]] -- *This CL library allows you to spawn local or remote processes and shell pipes. It lets me use CL in many cases where I would previously write shell scripts.*

[[forsh in Forth|https://bitbucket.org/cowile/forsh]] -- *forsh is a shell built on top of gforth. It allows one to easily operate a unix-like operating system without leaving the gforth environment*

[[Ammonite-Ops in Scala|http://www.lihaoyi.com/Ammonite/#Ammonite-Ops]] -- *a library to make common filesystem operations in Scala as concise and easy-to-use as from the Bash shell*

[[HSH in Haskell|https://github.com/jgoerzen/hsh/wiki]] -- *HSH is designed to let you mix and match shell expressions with Haskell programs.*

[[Caml-Shcaml: an OCaml Library for Unix Shell Programming|https://scholar.google.com/scholar?cluster=16784460611035264561&hl]]

[[janestreet/shexp|https://github.com/janestreet/shexp]] -- *Shexp is composed of two parts: a library providing a process monad for shell scripting in OCaml as well as a simple s-expression based shell interpreter. Both provide good debugging support.*

[[closh|https://github.com/dundalek/closh]] -- *Bash-like shell based on Clojure*.  This may have some of its own syntax, but it also uses Clojure syntax.

[[rash|http://rash-lang.org]] -- Racket #lang for shell scripting and interaction.  Allows pipelines to mix processes and Racket functions, has user-definable pipeline operators, lets you embed normal Racket and shell-style Rash code within each other, and inherits all of Racket's features.

[xshell](https://docs.rs/xshell/0.1.8/xshell/) -- *xshell makes it easy to write cross-platform "bash" scripts in Rust*


### Internal Awk DSLs

[[FuncShell – A Haskell-based alternative to awk|https://news.ycombinator.com/item?id=14236830]] -- Also has links to [[sqawk|https://github.com/dbohdan/sqawk]] in SQL, [[luawk|https://github.com/HeinrichHartmann/luawk]] in Lua.

### Internal Build Tool DSLs

As with shells, each language community has explored idea of using their language to express build rules.

[[SCons in Python|http://scons.org/]] -- *Configuration files are Python scripts--use the power of a real programming language to solve build problems*

[[Rake in Ruby|https://github.com/ruby/rake]] -- *Rakefiles (rake's version of Makefiles) are completely defined in standard Ruby syntax*.  The book Beautiful Code has an essay by Matz which discusses why this is possible and nice in Ruby.

[[Jake in JavaScript|http://jakejs.com/docs#overview_jakefile_syntax]] -- *A Jakefile is just executable JavaScript. You can include whatever JavaScript you want in it.*

[[Grunt in JavaScript|http://gruntjs.com/sample-gruntfile]] -- This is called a "task runner" rather than a build tool.  A **shell** is also a task runner!  The Gruntfile can execute arbitrary code and do I/O, i.e. read package.json files.

[[Shake in Haskell|http://shakebuild.com/why]] -- *Shake is implemented as a Haskell library, and Shake build systems are structured as Haskell programs which make heavy use of the Shake library functions*

[[sbt in Scala|http://www.scala-sbt.org/0.13/docs/index.html]] -- *Scala-based build definition that can use the full flexibility of Scala code*


### Shell Complements

[[ShellJs|https://github.com/shelljs/shelljs]] -- This is the opposite of a shell in JavaScript -- it's all the Unix utilities in JavaScript, and you use JS as your shell language.

## Scientific Workflow Languages

[Scientific Workflow System](https://en.wikipedia.org/wiki/Scientific_workflow_system) on Wikipedia has a huge list.

- [Cuneiform](https://cuneiform-lang.org/) -- *Cuneiform combines the strong points of functional programming languages, distributed databases, and workflow management systems.*
  - [Cuneiform: Past, Present, and Future](http://unbounded-places.net/journal/cuneiform-past-present-and-future.html).  Integrates with bash, Perl, Python, and R.
- [Nextflow](https://www.nextflow.io/) -- an external DSL, e.g. `process { }`.  *Nextflow enables scalable and reproducible scientific workflows using software containers. It allows the adaptation of pipelines written in the most common scripting languages.*
- [Common Workflow Language](http://www.commonwl.org/) -- *The Common Workflow Language (CWL) is a specification for describing analysis workflows and tools in a way that makes them portable and scalable across a variety of software and hardware environments, from workstations to cluster, cloud, and high performance computing (HPC) environments. CWL is designed to meet the needs of data-intensive science, such as Bioinformatics, Medical Imaging, Astronomy, Physics, and Chemistry.*
- [SciPipe](https://github.com/scipipe/scipipe) -- *SciPipe is a library for writing scientific workflows (sometimes also called "pipelines") of shell commands that depend on each other, in the Go programming language*
- [HN thread on dgsh](https://news.ycombinator.com/item?id=13352659) mentions many similar systems.


## POSIX Shells

See list starting at http://www.oilshell.org/cross-ref.html#bash

TODO: add links

GNU bash -- most popular shell in the world, on Linux, Mac, Windows

ksh / pdksh / mksh -- ksh was a proprietary extension of the original Bourne shell; pdksh was an open source clone of ksh; mksh is a fork of pdksh and used on Android.

dash / busybox ash (same lineage)

busybox hush -- shell in one file.

[yash](https://yash.osdn.jp/index.html.en) -- *Yash, yet another shell, is a POSIX-compliant command line shell written in C99 (ISO/IEC 9899:1999). Yash is intended to be the most POSIX-compliant shell in the world while supporting features for daily interactive and scripting use.* -- Has Debian and Fedora packages.

zsh (not POSIX compatible by default) 


## Publications and Academic Papers

TODO:

* Thompson shell 
* Bourne Shell
* ksh paper (Usenix)
* bash papers


[[A Pipe Has Two Ends. Using APL in a multiprocess/multiprocessor environment.|https://kar.kent.ac.uk/13447/]] -- 1989.  *A proposal for a flexible but easy to use syntax.*  ... *I offer for general consideration a device that allows data to be piped out of APL, through (a series of) shell commands, and back into APL.*

TODO

## Videos

Programming Design and Implementation

TODO

## Books

Programming Design and Implementation

See http://www.oilshell.org/cross-ref.html

TODO

## Tools  / Software

See http://www.oilshell.org/cross-ref.html

## Pages with Collections of Links

[[Unix Shell on Wikipedia|https://en.wikipedia.org/wiki/Unix_shell]] -- Some useful links, most of which are on this page.

[[List of build automation software on Wikipedia|https://en.wikipedia.org/wiki/List_of_build_automation_software]]

[[UNIX Shell Implementations on rosettacode.org|https://rosettacode.org/wiki/Category:UNIX_Shell_Implementations]] 

[[comp.unix.shell thread|http://unix.derkeiler.com/Newsgroups/comp.unix.shell/2009-10/msg00324.html]] -- A huge list of links to shell implementations.

## Other Interesting Links

[[libc manual: Implementing a Job Control Shell|https://www.gnu.org/software/libc/manual/html_node/Implementing-a-Shell.html]]

[[Notes on coprocesses|http://www.ict.griffith.edu.au/anthony/info/co-processing/general_hints.txt]]
