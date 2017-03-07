Idea: Use "Lisp-like AST metaprogramming, but with Syntax".

- Julia -- `:(expr)` or `quote/end` for quotation, and `$var` for interpolation
  - http://docs.julialang.org/en/stable/manual/metaprogramming/
  - https://en.wikibooks.org/wiki/Introducing_Julia/Metaprogramming
- Elixir metaprogramming uses `quote/end` for quotation, and `unquote` for interpolation. (In fact the entire Elixir language appears to be done with AST metaprogramming, since it's on top of Erlang.)
- [[scalameta.org|http://scalameta.org/]] -- q"" for quotation, `$var` for interpolation.
- R metaprogramming -- everything is quoted implicitly because it's lazily evaluated
  - `substitute`, `deparse`, `eval`, etc.  Need to look at examples.
  - R is unique in that has lazy evaluation?  So everything can be metaprogrammed before using it?
  - [[Non-standard evaluation|http://adv-r.had.co.nz/Computing-on-the-language.html]] by Hadley Wickham
  - [[Oil and the R Language]]

- Clang AST

I saw a video where people asked why Clang source tools generate textual changes rather than AST changes... and this is a good example. People for some reason think that ASTs are "cleaner" or more usable, but they can be a pain. 

https://news.ycombinator.com/item?id=13630134