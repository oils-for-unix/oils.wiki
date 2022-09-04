Back to [[Contributing]] / [[Oil Dev Cheat Sheet]]

## Caveats

The incremental build is correct in almost all cases. EXCEPTIONS:

- If you change the lexer (e.g. `frontend/lexer_def.py`), `ninja _bin/cxx-dbg/osh_eval` won't reflect it.  Because that is shared with the Python build `build/py.sh all`.
- If you change `*/NINJA-steps.sh`, it won't be reflected.  (TODO: add these as implicit deps?)




