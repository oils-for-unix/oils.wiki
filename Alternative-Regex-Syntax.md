This page lists projects that provide an alternative to traditional regex syntax, e.g. POSIX `[[:digit:]]+` or Perl `\d+`.

**It's freely editable**, so please add your projects here.

Related: [[Alternative Shells]]

## Regex / Regular Language Projects

### Languages That Compile to Regex

Little languages with their own syntax that compile to common regular expressions like POSIX or PCRE.

- [Oil's Egg Expressions](https://www.oilshell.org/release/latest/doc/eggex.html)
  - Translates to POSIX ERE for use with grep, awk, sed
  - Literal strings are quoted; operators are unquoted / unescaped
  - Reuse and composition of of patterns
- [kleenexp](https://github.com/SonOfLilit/kleenexp) - *modern regular expression syntax everywhere with a painless upgrade path*
- [SRL - Simple Regex Language](https://web.archive.org/web/20231227033711/https://simple-regex.com//).  *Regular Expressions Made Simple* ([Hacker News Comments](https://news.ycombinator.com/item?id=12384862))
- [Melody](https://github.com/yoav-lavi/melody) - *Melody is a language that compiles to regular expressions and aims to be more easily readable and maintainable* ([Hacker News Comments](https://news.ycombinator.com/item?id=30358554))
- [Pomsky](https://pomsky-lang.org/) (formerly Rulex) - *A new, portable, regular expression language.* Hacker News comments in [June 2022](https://news.ycombinator.com/item?id=31690878) and [December 2022](https://news.ycombinator.com/item?id=34183944), [Lobster](https://lobste.rs/s/7siipy/pomsky_portable_modern_regular)
- [Remake](https://github.com/ethanpailes/remake) - *A Rust library and programming language for composing regular expressions*
- [REXS](https://github.com/uellenberg/REXS) - a language that compiles to regular expressions, and a JavaScript library as the compiler.

### Builders

Libraries for creating regular expressions using the syntax of their parent language.

- [Verbal Expressions](http://verbalexpressions.github.io/JSVerbalExpressions/) - *A JavaScript library that helps to construct difficult regular expressions*. [Also ported to many languages](https://github.com/VerbalExpressions).
- [Rex](https://github.com/hedhyw/rex) - *Flexible regular expressions constructor for Golang.*
- [Super Expressive](https://github.com/francisrstokes/super-expressive) - *A zero-dependency JavaScript library for building regular expressions in (almost) natural language* ([Hacker News Comments](https://news.ycombinator.com/item?id=25857753))
- [Re](https://github.com/ocaml/ocaml-re) - *An OCaml regular expression library, in addition to Perl, Posix, Emacs, Shell and PCRE syntax, it supports writing regexps using declarative higher level combinators*
- [Tyre](https://github.com/Drup/tyre) - *A set of combinators to write type-safe regular expressions, allowing automatic extraction and modification of matched groups. In Ocaml, bidirectional*
- [Edify](https://github.com/luciferreeves/edify) - A Python library that allows you to easily create regular expressions for matching text in a programmatically-friendly way. It also allows you to verify a string quickly by providing commonly used regex patterns in its extensive set of built-in patterns.
- [natural-regex](https://github.com/mbasso/natural-regex) - a JavaScript library to compose regular expression

#### Lisp-Like Syntax

- [Emacs' Rx Expressions](https://www.gnu.org/software/emacs/manual/html_node/elisp/Rx-Notation.html) - *Structured regex notation based on s-expressions built into Emacs*
- [Scheme Regular Expressions](https://srfi.schemers.org/srfi-115/srfi-115.html) - first introduced in [SCSH](https://scsh.net) as an s-expression based alternative to the more common string based description.
- [luna](https://github.com/AbhinavOmprakash/luna) - *A Clojure DSL That Translates to Regex* ([Hacker News Comments](https://news.ycombinator.com/item?id=29217755))

### Alternative Approaches

Alternatives to POSIX regular expressions, PCRE, etc. that differ significantly and don't normally compile to them.

- [Structural Regular Expressions](https://doc.cat-v.org/bell_labs/structural_regexps/) - *The current UNIX text processing tools are weakened by the built-in concept of a line. There is a simple notation that can describe the `shape' of files when the typical array-of-lines picture is inadequate. When operations using these expressions are composed, the result is reminiscent of shell pipelines.* Structural expressions were originally implemented in the command language for Plan 9's [sam](http://sam.cat-v.org/) text editor, and later in [acme](http://acme.cat-v.org/). More recently it has been used in [vis](https://github.com/martanne/vis).
- [Raku Grammars](https://www.perl.com/article/perl-6-grammers-part-1/)
  - Literal strings are quoted; operators are unquoted / unescaped
- [Lua's Patterns](https://www.lua.org/manual/5.4/manual.html#6.4.1) - Lua's pattern-matching is a (deliberate) subset of what POSIX regular expressions can do. As Roberto Ierusalimschy writes in *Programming in Lua*: "The main reason for this decision is size: a typical implementation of POSIX regular expressions takes more than 4000 lines of code, which is more than half the size of all Lua standard libraries together. In comparison, the implementation of pattern matching in Lua has less than 600 lines" (77, 4th edition).
- [Wolfram String Patterns](https://reference.wolfram.com/language/guide/StringPatterns.html) -- *The Wolfram Language's symbolic string patterns provide a compact yet readable basis for sophisticated string operations. Included directly in programs, or symbolically generated on the fly, ...*
- [MUMPS Pattern Match Operator](http://71.174.62.16/Demo/AnnoStd?Frame=Main&Page=a901017) - Circa 1967, present in the 1977 ANSI MUMPS language standard.
- [sgrep](https://www.cs.helsinki.fi/u/jjaakkol/sgrep.html) - structured grep is a tool for searching and indexing text, SGML, XML and HTML files and filtering text streams using structural criteria. The data model of sgrep is based on regions, which are nonempty substrings of text. See [Region Expressions](https://www.cs.helsinki.fi/u/jjaakkol/sgrepman.html#ss0.7)

## Parsing Libraries

Parsing Expression Grammars
- [LPeg](https://www.inf.puc-rio.br/~roberto/lpeg/)
- [Rosie Pattern Language](https://rosie-lang.org/)

Parser Combinators
- Haskell
  - [Parsec](https://hackage.haskell.org/package/parsec)
  - [Attoparsec](https://hackage.haskell.org/package/attoparsec)
  - [regex-applicative](https://hackage.haskell.org/package/regex-applicative) - Regex-based parsing with applicative interface
- Rust
  - Combine ([Lib.rs](https://lib.rs/crates/combine), [Docs.rs](https://docs.rs/combine))
  - Nom ([Lib.rs](https://lib.rs/crates/nom), [Docs.rs](https://docs.rs/nom))

## Links

- <https://wiki.c2.com/?AlternativesToRegularExpressions> (as of 2022, last edited in 2014)


