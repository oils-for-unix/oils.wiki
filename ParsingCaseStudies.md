What algorithms and tools do production-quality languages use for parsing?

- lexing
- parsing, including operator precedence parsing
- AST representation

TODO: Add links


## POSIX Shells

- bash: multiple parsers.
   - yacc is used for the command language (judged to be a mistake in retrospect). 
   - recursive descent (Wirth-style) is used for arithmetic, i.e. `$(( ))`
- dash: hand-written lexer, recursive descent parser, generated AST nodes
- mksh: stateful lexer
- zsh: 

## Alternative Shells

See [[ExternalResources]]

## Other Language Implementaitons

- Python
   - hand-coded lexer with indentation stack
   - generated parser
   - generated AST, with Zephyr ASDL
- Ruby
- Perl
- v8
- Clang -- hand-written parser
- Go: hand-written C that was automatically converted to Go
- CoffeeScript: hand-coded lexer with regexes, token "fixups", JISON bottom up parser
