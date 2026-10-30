This is a big list of alternative shells!  (As opposed to the common POSIX-ish shells like bash and zsh)

Some of them are more like languages, and some are more interactive.  Some are active and some are dormant.  They are written in many different languages.

This wiki page is EDITABLE.  If you know of another significant or interesting shell, please add a link.  **If it's a DSL embedded in another language (like Python or Haskell), add it to [[Internal DSLs for Shell]].**

Related: [[ExternalResources]] / [[Alternative Regex Syntax]] / [[Survey of Config Languages]] / [[Interactive Shell]] 


## Active Alternative Shell Languages
    
[Oils](https://www.oilshell.org/) -- Both OSH and YSH.  *Our upgrade path from bash to a better language and runtime.*  Written in [high-level, Python-based DSLs](https://www.oilshell.org/blog/2021/01/why-a-new-shell.html#why-is-it-written-in-python).  FAQ: [Why Create a New Unix Shell?](https://www.oilshell.org/blog/2021/01/why-a-new-shell.html)

[[Fish Shell|https://fishshell.com/]] -- Probably the most popular non-POSIX shell (on Linux).  Focused on the interactive use case, but also has a new programming language.  Written in Rust.

[[PowerShell|https://github.com/PowerShell/PowerShell]] -- Microsoft's shell that deals with structured data, and has "workflows".  Even works on Unix.  Depends on a big VM.  850K lines of C# code.

[C shell (tcsh)](http://www.tcsh.org) — Command language interpreter usable both as an interactive login shell and a shell script command processor. It includes a command-line editor, programmable word completion, spelling correction, a history mechanism, job control and a C-like syntax.  ([C Shell on Wikipedia](https://en.wikipedia.org/wiki/C_shell).  This is the oldest non-POSIX shell!  Originally written by Bill Joy, who also wrote vi, etc.)

[[NGS|https://ngs-lang.org/]] ([[Blog by Ilya Sher|https://ilya-sher.org/category/ngs/]]) -- Next Generation Unix Shell.  Modern programming language built ground up for Ops tasks.  Written in C.

[[Elvish|https://github.com/elves/elvish]] -- Goal: shell as a real programming language; structured data like lists and maps.  Relies on lambdas for e.g. control structures.  Extends output capture and pipelines to support structured data.  Non-POSIX syntax, but generally looks familiar to POSIX shell users (barewords as strings, prefix syntax, etc.).  Interactive shell enhancements.  Written in Go.

[[Murex|https://github.com/lmorg/murex]] -- *Murex is a cross-platform shell like Bash but with greater emphasis on writing safe shell scripts and powerful one-liners while maintaining readability.*  Written in Go.  [[Website|https://murex.rocks]].

[[Ion Shell|https://github.com/redox-os/ion]] -- Part of Redox OS, written in Rust.  So far it looks like a fairly conservative design -- a cleaned-up version of shell, similar to Oil.  But it doesn't have the goal of bash compatibility.

[[Oh Shell|https://github.com/michaelmacinnis/oh]] -- Goal: combine good programming features and an interactive shell. Influenced by Lisp, has prototypical inheritance, CSP with channels and threads.  Oh is a new implementation of the Choc Shell in Go.  This [2010 master's thesis](https://curve.carleton.ca/system/files/etd/fcdff6c2-8e1e-49a3-8773-e524c4960d96/etd_pdf/728a5a85a446693b96be60aeb50ee505/macinnis-chocacommandandprogramminglanguage.pdf) (PDF, 182 pages) has a great historical overview of shells and a motivation for putting programming language features in a shell.

[[nushell|https://github.com/nushell/nushell]] -- Focused on pipes and tabular data (compare with [[Structured Data in Oil]]).  ls and ps are a table.  Not POSIX compatible, and it's not clear if it's Turing-complete.  Initiated and first released in 2019.  Written in Rust with async/await.  Uses many Rust libraries for JSON, YAML, TOML, etc. 

[liljencrantz/crush](https://github.com/liljencrantz/crush) -- *an attempt to make a traditional command line shell that is also a modern programming language. It has the features one would expect from a modern programming language like a type system, closures and lexical scoping, but with a syntax geared toward both batch and interactive shell usage.*  Written in Rust.  (from the original author of fish)

[Zuo](https://github.com/racket/zuo) - *A Tiny Racket for Scripting*.  [HN Comments](https://news.ycombinator.com/item?id=31017057).  *Zuo is a tiny Racket with primitives for dealing with files and running processes, and it comes with a make-like embedded DSL  ... Compile zuo.c with a C compiler. No additional files are needed, other than system and C library headers. No compiler flags should be needed.*  Written in ~8000 lines of C, mostly in a single file.


### Shell/Python Hybrids (same spirit as YSH!)

[[xonsh|http://xon.sh/index.html]] -- Xonsh is a Python-powered, cross-platform, Unix-gazing shell language and command prompt. The language is a superset of Python 3.5+ with additional shell primitives that you are used to from Bash and IPython. It works on all major systems including Linux, OSX, and Windows. Xonsh is meant for the daily use of experts and novices.

[Koi](https://koi-lang.dev/#fn) -- *A minimalistic language, mainly aimed at shell scripting.  Köi is inspired by Rust, Python, JavaScript, Lua and Bash.*  Written in Rust. 

[[ABS Language|https://github.com/abs-lang/abs]] ([abs-lang.org](https://www.abs-lang.org/))-- *ABS is a scripting language that works best when you're scripting on your terminal. It tries to combine the elegance of languages such as Python, or Ruby, to the convenience of Bash.*  Written in Go.

[[Shell++|https://github.com/alexst07/shell-plus-plus]]  *I wanted a language that runs shell commands like Bash, and manipulate data structure with the ease of Python, I searched, but I did not find any that met my requirements, so I decided to use my free time to create one.*  Written in C++.  (clean code!)

[Hush](https://hush-shell.github.io/) -- *While being somewhat similar to scripting languages like Lua, Python and Ruby, ... Hush strives to feel pretty much like Bash when it comes to shell capabilities.*.  Written in Rust.  [Hacker News Thread](https://news.ycombinator.com/item?id=31163083).

[Marcel](https://marceltheshell.org) -- Commands pipe Python values instead of strings. No "sublanguages", instead Python function are
used to customize commands. Scripting is done in Python, by importing a module containing marcel's features. Includes commands for database access and distributed execution (sending same command to all nodes of a cluster and integrating results).

### More

[[Neugram|https://github.com/neugram/ng/blob/master/docs/shell.md]] -- there is a command language with `$$`, but the control flow looks like Go rather than shell.  Pipes?

[Nash](https://github.com/NeowayLabs/nash) -- Nash is a system shell, inspired by plan9 rc, that makes it easy to create reliable and safe scripts taking advantages of operating systems namespaces (on linux and plan9) in an idiomatic way.

[[Mash Shell|http://mash-shell.org/]] ([[Github|https://github.com/mdr/mash]]) -- An object shell.  Dealing with structured data.  Written in Scala.  See [[Command vs Expression Mode]]

[[Another Mash Shell|http://web.mit.edu/~svalente/src/mash/mash.html]] -- *Mash is the "Make Shell." It is a simple scripting language used to build programs (and other files) from source files.*  No source code?

[[dgsh - Directed Graph Shell|https://www.spinellis.gr/sw/dgsh/]] -- A fork of bash which supports "multipipes" and blocks!

[[Shill|http://shill.seas.harvard.edu/]] -- *Scripting with Least Privilege*.  Built on Racket, but it appears to be making its way from research into production?  The language looks more like JavaScript than a shell.

[[execline|http://skarnet.org/software/execline/]] -- execline is a — _**non-interactive**_ — scripting language, like sh ; but its syntax is quite different from a traditional shell syntax. The `execlineb` program is meant to be used as an interpreter for a text file; the other commands are essentially useful inside an execlineb script.

[[Ergonomica|https://github.com/ergonomica/ergonomica]] -- A shell written in Python using some libraries like python-prompt-toolkit.  I'm including it in this section rather than grouping it with `xonsh` below because it appears to have its own language.  It has map and filter, not sure about other constructs.

[Magritte](https://github.com/prg-titech/magritte) -- *[Magritte is] a general-purpose language that is viable as a shell scripting language.  Like shells, it manages concurrent processes which are composed [... with pipes]. Unlike traditional pipes, Magritte pipes can process rich values.  [The language has] features such as data structures and lambda functions with lexical scope, as well as systems for automatic process cleanup and error handling. The syntax is  designed for command-line usability.  This work presents an implementation, along with a proposed method of integration with a POSIX system.* ([72-page thesis](http://files.jneen.net/academic/thesis.pdf))

[Atom](https://github.com/adam-mcdaniel/atom) -- *Bash scripting needs to be outlawed*.  Written in Rust.

[Dune](https://github.com/adam-mcdaniel/dune) -- The successor to Atom, from the same author. Offers a few niche metaprogramming features such as quoting (borrowed from [Lisp](https://github.com/adam-mcdaniel/wisp)), operator overloading, and macros.

[[modernish|https://github.com/modernish/modernish]] -- *Modernish is a library for shell script programming which provides features like safer variable and command expansion, new language constructs for loop iteration, and much more.*  I would describe it as an overhaul of shell, written in shell!  That is, it's more of a language than a library.

[Zrc](https://github.com/Edd12321/zrc) -- *Almost-EIAS:* A Tcl-inspired shell and scripting language written in C++ that supports Tcl features like custom keywords, functions with rich return values, lexical scoping and slightly more syntax than "regular" Tcl. It is very experimental, so syntax may change a lot in the future.

[Janet Shell](https://janet-shell.org/) -- Interactive shell for system commands mixed with [Janet](https://janet-lang.org/), a Lisp-like language. Supports plugins. Last commit in January 2020

[Yori](http://www.malsmith.net/yori/) -- Interactive shell patterned on CMD that's specific to Windows.  Enhancements are primarily to interactive scenarios.  Written in C, runs on ancient versions of Windows without requiring dependencies or installation.

[NYoSh](https://github.com/CampagneLaboratory/NYoSh) -- A shell implemented in jetbrains MPS. Paper: [Composable languages for bioinformatics: the NYoSh experiment](https://peerj.com/articles/241/)

[[Hilbish|https://rosettea.github.io/Hilbish/]] ([Github](https://github.com/Rosettea/Hilbish)) -- Interactive shell that is configured and scripted in the Lua programming language.

[schemesh](https://github.com/cosmos72/schemesh) -- Interactive shell that mixes shell syntax with Scheme (provided through [Chez Scheme](https://github.com/cisco/chezscheme), which must be installed). Supports job control, interactive line editing, autocompletion, history, and the familiar Unix shell syntax with a few differences in detail. Also supports structured pipelines inspired by nushell, but with shell and Scheme semantics.

[scsh](http://scsh.net/) -- For scripting only: incorporates shell pipelines into the Scheme48 implementation. Also provides many Posix system calls and a macro that works like the awk language, but with Scheme syntax.

## Translators / Transpilers

[[Batsh|https://github.com/BYVoid/Batsh]] -- *A language that compiles to Bash and Windows Batch*.  Written in OCaml.  Not that active.  Looks a bit like JavaScript, i.e. not a shell-like syntax.

[cotowali](https://github.com/cotowali/cotowali) --  *A statically typed scripting language that transpile into POSIX sh*.  Written in V.  [Hacker News Thread](https://news.ycombinator.com/item?id=30802186).

[powscript](https://github.com/coderofsalvation/powscript) -- *transpiler written in bash: painless shellscript, indentbased, coffee for the shell*.  Big bash codebase!

[Amber](https://amber-lang.com/) -- *A language compiled to Bash. A modern, type-safe programming language that catches bugs and errors at compile time.*

## Active / New POSIX Shells

[Brush](https://github.com/reubeno/brush) -- *(Bo(u)rn(e) RUsty SHell) is a POSIX- and bash-compatible shell, implemented in Rust* ([HN comments](https://news.ycombinator.com/item?id=43908368))

[cash](https://github.com/tomcoolpxl/cash) -- *A bash-language shell whose execution model is Win32, hosted in Windows Terminal.  No POSIX emulation layer, no VM, no msys-2.0.dll underneath.*  Bash 5.3 compatible: about 900 scripts from 50 projects give the same output as Git Bash 5.3.  Written in Rust, absorbed from Brush and modified; carries the Unix userland (coreutils, sed, awk, grep, find, tar, zip, 7z, rar, lsof, ss, top) built in, so a bare Windows machine gets a complete Bash.

[Gash](https://savannah.nongnu.org/projects/gash) -- Part of the Guix project.  *Gash is a POSIX-compatible shell written in Guile Scheme.  It provides both the shell interface, as well as a Guile library for parsing shell scripts. Gash is designed to bootstrap Bash as part of the Guix bootstrap process.  We are planning to develop Gash into a general-purpose shell and tool for building interfaces between Scheme and the shell.*

[mrsh](https://mrsh.sh/) --  *A minimal POSIX shell*, which is structured as a library and a `/bin/sh` that consumes it.  Written in C99.

[toysh](http://landley.net/toybox/) is part of toybox (written in C).  Note: busybox has forks of ash (Almquist shell) and hush.

[GSH: A POSIX Shell for Windows](https://github.com/AdaCore/gsh) -- *GSH is an implementation of a POSIX shell developed for the Windows platform. The aim of the project is to provide an efficient UNIX shell instantiation for Windows, for non interactive usage.*  Written in Ada!  Event: <https://archive.fosdem.org/2019/schedule/event/ada_shell/>

## Proprietary Shells

**CDL: Component Distribution Language** in [HeliOS, a Parallel Unix-like OS for the Transputer](https://en.wikipedia.org/wiki/HeliOS). ([PDF Book](http://www.transputer.net/hbooks/techref/hbk.pdf)).  It has `|` for compatibility with Unix pipes, but also `^^` for parallel invocation, `<>` for bidirectional pipe, and `|||` for load balancing pipe.  (Some newer "HPC" shells also have the equivalent of `|||`.)  This was a commercial product, but is now apparently GPLv3 (although I think it's still tied to a particular OS and hardware).

[ch](https://www.softintegration.com/docs/ch/shell/) *is a C language shell and genuine C shell, an alternative to MS-DOS in Windows*.  From a [comment by taviso](https://news.ycombinator.com/item?id=26124146).

## Dormant/Historical

[[Bish|https://github.com/tdenniston/bish]] -- *Bish is a lightweight language created to bring shell scripting into the 21st century. It gives programmers the comfort of modern syntax but compiles to Bash*.  Written in C++.  Looks more like JavaScript than a shell though.

[[daudin|https://github.com/terrycojones/daudin]] -- `daudin` is a UNIX command-line shell based on Python. The aim is to provide an interactive shell that is as convenient to use as the regular shell (in particular providing pipelines) but which has Python as its programming language. By default, `daudin` will use your `SHELL` environment variable (with a `-c` argument) as the shell to execute non-Python commands with.

[[shok|http://shok.io/]] ([[Github|https://github.com/nfomon/shok]]) -- Cross-platform shell, appears to be dormant as of 2014.  [[Hacker News Thread|https://news.ycombinator.com/item?id=6978496]].  Written in C++ (with Boost), and some Python.

[[es shell|https://wryun.github.io/es-shell/]] -- "A shell with higher order functions".  Based on Lisp and has garbage collection.  Influenced by the rc shell.

[[rc shell|https://scholar.google.com/scholar?cluster=8039020473461085552]] -- The Plan 9 Shell.  No word splitting.  Feature set is very similar to Bourne shell or bash, but the syntax is entirely different.  "Nobody really knows what the Bourne shell's grammar is". There is also a [unix reimplementation](https://github.com/rakitzis/rc) which is on most linux package managers.

[[v6 shell|https://github.com/JNeitzel/v6shell]] -- *Osh(1) is an enhanced, backward-compatible port of the Sixth Edition Thompson shell.*

[[PLASH Shell|http://www.cs.jhu.edu/~seaborn/plash/html/]] -- Principle of Least Authority Shell.  Very interesting!  Would be nice to take some lessons from this.

[[Inferno mash shell|http://www.vitanuova.com/inferno/man/1/mash.html]] -- with [[builtin make functionality|http://www.vitanuova.com/inferno/man/1/mash-make.html]]

[[Smoosh|https://github.com/mgree/smoosh]] -- Smoosh is a formalization of the POSIX shell standard.

## Distributed Shells

[[DSH / Dancer's Shell|https://www.netfort.gr.jp/~dancer/software/dsh.html.en]] -- circa 2003, doesn't seem active.  ''dsh is an implementation of a wrapper for executing multiple remote shell (rsh/remsh/ssh) commands. rsh/remsh/ssh are wrappers for executing shell (ksh/bash/zsh/tcsh/sh .. etc... ) on remote hosts.''


## Interactive Shells

This section is for shells which are only interactive -- they do not define a new syntax for programming, i.e. they borrow the syntax from another language or combination of languages.

[[tako|https://takoshell.org/]] -- Fork of xonsh.

[[xiki|http://xiki.org/]] -- xsh tries to bring the wiki structure to the command line. *Type Ctrl+X in your favorite shell (bash or zsh etc), and youll expand the command in xsh (Xiki Shell). Then you can type to filter down the output. No need to pipe to grep. Xiki runs in your text editor, so everything is editable text. Type commands anywhere. Edit the output. (Vs. typing commands at the bottom, and read-only output.) Intermix menus, headings, bullet points, wherever you want. Xiki == executable wiki.* - Written in ruby.

## Related Languages

[Tcl](https://wiki.tcl-lang.org/) — *Everything is a string.*  A scripting language and interactive shell that has been described as a bastard child of Bash and Lisp.  `$foo` variable substitution works like `"$foo"` in the POSIX shell, eliminating a class of bugs.  Quoting uses balanced delimiters — `{...}` — eliminating escaping hell when doing nested quoting (which is essential for nested data structures).  Written in C as a library and embedded in a bunch of software.  [Tclreadline](https://github.com/flightaware/tclreadline) provides additional interactive capabilities.



