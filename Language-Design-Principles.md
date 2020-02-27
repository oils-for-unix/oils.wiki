- Syntax and Semantics Should Correspond
  - The same semantics should use the same syntax
  - Different semantics should use different syntax
  - e.g. discussion in [The Five Meanings of #](http://www.oilshell.org/blog/2016/10/28.html)
- There Should Only Be One Kind of Expression
  - Shell has at least 3 to 4  recursive expression languages: arith, bool, word, and bash has regex.
    - While Oil has just one expression language.  Eggexes are "first class"
  - Exception: Globs

