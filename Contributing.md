Quick Start
-----------

    git clone git@github.com:oilshell/oil.git    # or use your own fork

    ./unit.sh one core/lexer_test.py  # Run an individual unit test

    ./build.sh pylibc         # build the core/libc.c Python extension
    ./unit.sh all             # run all unit tests

    ./spec.sh install-shells  # works on Ubuntu/Debian.  Makes a symlink for busybox ash.
    ./spec.sh smoke           # run a single file -- see spec tests in parallel
    ./spec.sh all             # run all spec tests in parallel



Details below.

Try It
------

Clone the repo and run `bin/osh`.  Basic things like pipelines, variables,
functions, etc. should work.

    bash$ bin/osh
    osh$ name=world
    osh$ echo "hello $name"
    hello world



Requirements
------------

The above example should work on any Unix, including OS X.

But right now **development** is best done on Linux.  This is mainly because
the tests run against four other shells (bash/dash/zsh/mksh), and I personally
haven't ever run those shells on OS X.

Building It and Running Tests
-----------------------------

Python's builtin `glob` and `fnmatch` modules don't match libc in some cases
(e.g. character classes).  To fix that, build the `core/libc.c` wrapper:

    $ ./build.sh pylibc

Now `bin/osh` will use libc's globbing.

(This has only been tested on Linux.)

Running Three Kinds of Tests
----------------------------

There are three kinds of tests: unit tests, spec tests, and "wild tests".

Unit tests are in Python:

    $ ./unit.sh all
    $ ./unit.sh one osh/word_parse_test.py

(`unit.sh` is a simple wrapper that sets `PYTHONPATH`)

Spec tests are written with the `sh_spec.py` framework:

    $ ./spec.sh install-shells
    $ ./spec.sh all     # all in parallel
    $ ./spec.sh smoke   # a single file -- look at the list of functions

Output is in `_tmp/spec`.

"Wild tests" test the parser against code in the wild.  We don't have any
golden data to compare against, but whether the parse succeeds or fails is
useful for shaking out bugs, sort of like a fuzz test.

    $ ./wild.sh this-repo

This will run the parser on shell scripts in this repo, and put the output in
`_tmp/wild/oil-parsed`, which you can view with a web browser.

What Are Spec Tests?
--------------------

TODO

TODO
----

Right now the tests pollute your working directory with some temp files!



