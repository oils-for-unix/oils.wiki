Handling signals in Python exposes you to EINTR.

See [PEP 475 -- Retry system calls failing with EINTR](https://www.python.org/dev/peps/pep-0475/).  We're backporting this work.

Signals Oil cares about:

- SIGWINCH -- to get notified about Window size changes

