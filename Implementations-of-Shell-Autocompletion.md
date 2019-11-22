Back to [[Shell Autocompletion]]

## bash

- GNU readline does ad hoc tokenization of the shell command.  Does not use its parser.
- builtins: `complete`, `compopt`, `compgen`
- global variables: `COMP_WORDS`, `COMPREPLY` (out)
* completions maintained out of tree in `bash-completion`

## yash

- `lineedit/compparse.{c,h}` (~1300 lines) is a "simple parser for command line completion" that duplicates knowledge of the shell language.  It doesn't use its own parser much, if at all.
- `help complete` shows help for the extensive completion builtin.  Doesn't seem to understand the flags of its own builtins.
* completions maintained in-tree in `share/completion`

## zsh

TODO

* completions maintained in-tree

## fish

* has a `complete` builtin
* completions maintained in-tree