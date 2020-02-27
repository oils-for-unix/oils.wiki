- Syntax and Semantics Should Correspond
  - The same semantics should use the same syntax
  - Different semantics should use different syntax
  - e.g. discussion in [The Five Meanings of #](http://www.oilshell.org/blog/2016/10/28.html)
- There Should Only Be One Kind of Expression
  - Shell has at least 3 to 4  recursive expression languages: arith, bool, word, and bash has regex.
    - While Oil has just one expression language.  Eggexes are "first class"
  - Exception: Globs
- Shell has "topped out" in terms of its syntax.  We won't add more stuff like `${x@P)`, `${x^^}`, `cat <<< 'hi'`, or `exec 2>&1-`
  - Instead, Oil favors simple Python- or JavaScript- like expressions.
- Minimize the use of global options (`shopt`)
  - Oil started out with more of them, but I reduced them over time.  There are still a lot and they should
    be used sparingly.  (They should mostly be hidden under groups like `oil:all` too.)
  - Reasoning: Global state makes code harder to read.  It's a "hidden mode".


