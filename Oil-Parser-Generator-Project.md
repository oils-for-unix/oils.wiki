Back to [[Tasks Under NLNet Grant]]

This is an introduction to an important subproject of https://www.oilshell.org


- [Issue 594: Generate Parse Tables for pgen-native, and integrate it into oil-native](https://github.com/oilshell/oil/issues/594).  This is part of the translation to C++.  Right now we only have a slow parser in Python for the Oil expression language.


## Background

[How to Parse Shell Like a Programming Language](https://www.oilshell.org/blog/2019/02/07.html) explains our parsing approach.  This already works in Python:

```
$ bin/oil --ast-format text -n -c 'echo "hello $name"'
(command.Simple
  words: [
    (compound_word parts:[(Token id:Id.Lit_Chars span_id:0 val:echo)])
...
```

**And** it's already translated to C++:


```
$ _bin/cxx-dbg/osh_eval  -n -c 'echo "hello $name"'
(command.Simple
  words: [
    (compound_word parts:[(Token id:Id.Lit_Chars span_id:0 val:echo)])
```



## Related

- [[Oil Native Quick Start]]
