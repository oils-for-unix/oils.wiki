This is a common set of questions, enough so that I'm making a wiki page about it.

- Background: [Oil Is Being Implemented "Middle Out"](https://www.oilshell.org/blog/2022/03/middle-out.html) (with language-oriented programming, by translating Python to C++)
  - Particularly [the appendix](https://www.oilshell.org/blog/2022/03/middle-out.html#more-writing-on-middle-out-and-translation) has links

## First: I Encourage Parallel Experiments in Other Languages

I don't claim that Oil's strategy is the only way!  (However I will note that every POSIX-compatible shell is written in C, and there are deeper reasons for that than you might expect.  Shell is a thin layer over the Unix kernel, which has an interface specified in C.  Its major dependency is libc.)


[How to Rewrite Oil in Nim, C++, D, or Rust (or C)](https://www.oilshell.org/blog/2020/07/blog-roadmap.html#how-to-rewrite-oil-in-nim-c-d-or-rust-or-c) (Summer 2020)


## Why Not Use [Dynamic Language With JIT] instead of C++?

- https://old.reddit.com/r/ProgrammingLanguages/comments/umlo1x/brief_descriptions_of_a_python_to_c_translator/i878m3u/

## Why Not PyPy?

One answer here: https://lobste.rs/s/e6u4zi/garbage_collected_heap_c_shaped_like#c_kgepb7

## Why Not OCaml?

I think OCaml is probably the "top contender" -- it's has algebraic data types, garbage collection, and a predictable native compiler.

However, a huge part of a shell codebase is lexing and parsing, and I believe those are more naturally done with imperative / stateful languages.  (On the other hand, type checking is probably more natural in OCaml.  I say "probably" because location info and errors tend to drown out attempts at clean, short code.)

For example, ocamlyacc is no different than a parser generator in C.  There is no real advantage to OCaml there, and C/C++ are faster.  re2c ended up being a perfect code generator for Oil, and I would have to write OCaml bindings for its generated code, which I don't know how to do.

- [Good Subthread With Examples of Imperative Programming in OCaml](https://old.reddit.com/r/ProgrammingLanguages/comments/puao1v/im_using_python_now_2013/he2syf8/) -- to my eyes, writing a simple `for` loop and `continue` is awkward (short circuiting).  Shell and parsing are full of such code.


## Links

- [Zulip: Implementation Language FAQ](https://oilshell.zulipchat.com/#narrow/stream/266575-blog-ideas/topic/Implementation.20Language.20FAQ).  (requires login).  Go, Rust, D, Nim, etc.
  - I may copy more links here as necessary



