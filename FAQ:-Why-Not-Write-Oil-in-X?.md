This is a common set of questions, enough so that I'm making a wiki page about it.

- Background: [Oil Is Being Implemented "Middle Out"](https://www.oilshell.org/blog/2022/03/middle-out.html) (with language-oriented programming, by translating Python to C++)
  - Particularly [the appendix](https://www.oilshell.org/blog/2022/03/middle-out.html#more-writing-on-middle-out-and-translation) has links


## Why Not Use [Dynamic Language With JIT] instead of C++?

- https://old.reddit.com/r/ProgrammingLanguages/comments/umlo1x/brief_descriptions_of_a_python_to_c_translator/i878m3u/

## Why Not OCaml?

I think OCaml is probably the "top contender" -- it's has algebraic data types, garbage collection, and a predictable native compiler.

However, a huge part of a shell codebase is lexing and parsing, and I believe those are more naturally done with imperative / stateful languages.  (On the other hand, type checking seems more natural in OCaml (?))

For example, ocamlyacc is no different than a parser generator in C.  There is no real advantage to OCaml there, and C/C++ are faster.  re2c ended up being a perfect code generator for Oil, and I would have to write OCaml bindings for its generated code, which I don't know how to do.

## Links

- [Zulip: Implementation Language FAQ](https://oilshell.zulipchat.com/#narrow/stream/266575-blog-ideas/topic/Implementation.20Language.20FAQ).  (requires login).  Go, Rust, D, Nim, etc.


