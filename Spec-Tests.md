Back to  [[Contributing]].

Spec Tests are written with the [[sh_spec.py|https://github.com/oilshell/oil/blob/master/test/sh_spec.py]] framework.  There are some comments at the top of that file.

NOTE: Spec tests don't run in an isolated environment, but they should ([issue 42][]).  Right now I run them on Ubuntu 16.04.

[issue 42]: https://github.com/oilshell/oil/issues/42.

Quick start:

    $ ./spec.sh install-shells
    $ ./spec.sh smoke   # a single file -- look at the list of functions
    $ ./spec.sh all     # all in parallel


