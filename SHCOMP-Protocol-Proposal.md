This is DRAFT.  Don't circulate yet!

SHCOMP Protocol
---------------

- We have clients and servers.  Clients request completions.  Servers provide them.
  * A server is also called a "provider", because sometimes it runs in batch mode -- a CLI provider.

- Key idea: 
  - The binary itself (`git`, `npm`, `clang`) can be a completion provider, or a shell could be a completion provider!
  - That is, the completion logic could be written in C, JavaScript, or Python -- or it could be written in Elvish, ZSH, or Oil (or a `compleat`-like DSL).


- Request format
  - `SHCOMP_*` environment prefix.  `SHCOMP_` 
  - problem: you can't have NUL bytes?  Maybe the request comes on stdin then?  Can bash deal with that? 
    - read -d $'' ?

- Response format
  - netstrings are out because bash can't generate the length of a bytestring!

- Response format
  - Don't want newlines, because newlines can appear in filenames!  `touch $'\n'`.
  - So we use NUL delimited strings.  Maybe we have a length prefix for the array count.  `${#COMPREPLY[@]}`.
  - How to add complete help?
  - types?  `SHCOMP_REPLY@` is an array?  A string that starts with the ascii length and then a colon?

- Transports
  - CLI providers - environment variables
  - Coprocess providers (JSON?)
  - Maybe later: JSON-RPC like the language server protocol.  I don't necessarily see the need for multi-threaded
    servers, but we'll see.


