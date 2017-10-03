Languages are generally composed using strings in Unix.  This has well-known downsides like escaping problems leading to code injection attacks.

There are two ways that languages are composed using strings.

- One language can accept a string in another language (eval)
- One language can generate another: The most basic form of [[Metaprogramming]]

### Eval

- `sh` in `sh`: `eval 'echo hi'`
- `sh` in `awk`: `system('ls | wc -l')`
- `sh` in `make`: `$(shell find /)`
- `make` in `make`: `$(eval $(mycode))`




### Code Generation

- shell generating shell


- sed generating C
- awk generating C: TODO: Python build system had a sed example I rewrote in Awk.  Shell
