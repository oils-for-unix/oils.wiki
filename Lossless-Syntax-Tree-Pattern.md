
[[Making Tools Kythe-Compatible|https://kythe.io/docs/kythe-compatible-compilers.html]] -- I would have thought that Kythe had the LST concept, because it's basically an IDE, but I don't see it.  I guess that is because it's read-only?

### Style-Preserving Source Translators

- 2to3 -- for Python 2 to Python 3

### Source Reformatters

TODO: What data structures do these use?

- clang-format -- Clang AST
- gofmt -- Go AST module
- dartfmt
- yapf for Python
- [[prettier|http://jlongster.com/A-Prettier-Formatter]] for JavaScript

### Transpilers

These don't need to use the Lossless Syntax Tree because the resulting code won't be edited by a human.

- CoffeeScript, etc.
