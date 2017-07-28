Requirements
------------

I want Oil to work on any Unix including OS X, but right now **development** is best done on Linux.
This is mainly because the tests run against four other shells (bash/dash/zsh/mksh), and I personally
haven't ever run those shells on OS X.

Quick Start
-----------

    git clone https://github.com/oilshell/oil.git    # or use your own fork

    mkdir -p _tmp             # This directory tree is used by tests.

    build/dev.sh ubuntu-deps  # Python 3 headers, etc.
                              # Uses sudo apt-get, so it's for Ubuntu/Debian.
    build/dev.sh all          # build help, native/libc.c Python extension

    bin/osh                   # sanity check to make sure it works. 
                              # Make sure you have Python 2 installed.
                              # Ctrl-D to quit.

    test/unit.sh one core/lexer_test.py     # Run an individual unit test
    test/unit.sh all          # run all unit tests, less than a second

    test/spec.sh smoke        # run a single file -- see spec tests in parallel
    test/spec.sh all          # run all spec tests in parallel, ~11 seconds on 
                              # a fast i7 desktop

After you've run these tests, you're ready to work on Oil!  Details below.

Building It
-----------

Python's builtin `glob` and `fnmatch` modules don't match libc in some cases
(e.g. character classes).  To fix that, build the `core/libc.c` wrapper:

    $ ./build.sh pylibc

Now `bin/osh` will use libc's globbing.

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



