
What algorithms and tools do production-quality languages use for parsing?

## POSIX Shells

- bash: multiple parsers.  yacc is used for the command language (judged to be a mistake in retrospect)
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
- CoffeeScript: hand-coded lexer with regexes, token "fixups", JISON bottom up parser
