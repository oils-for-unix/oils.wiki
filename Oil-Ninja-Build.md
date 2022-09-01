Back to [[Contributing]] / [[Oil Dev Cheat Sheet]]

## Caveats

- 2022-08-31: The incremental build is correct in almost all cases.  However, if you change the lexer (e.g. `frontend/lexer_def.py`), `ninja _bin/cxx-dbg/osh_eval` won't reflect it.  Because that is shared with the Python build `build/py.sh all`.


