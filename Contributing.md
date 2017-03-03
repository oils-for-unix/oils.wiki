Quick Start
-----------

   git clone ...
   ./pybuild.sh libc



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

    $ ./pybuild.sh libc

Now `bin/osh` will use libc's globbing.

(This has only been tested on Linux.)

Running Tests
-------------

See the [Contributing] https://github.com/oilshell/oil/wiki/Contributing
page.

There are three kinds of tests: unit tests, spec tests, and "wild tests".

Unit tests are in Python:

    $ ./test.sh all-unit
    $ ./test.sh unit osh/word_parse_test.py

(test.sh is a simple wrapper that sets `PYTHONPATH`)

Spec tests are written with the `sh_spec.py` framework:

    $ ./spec.sh setup
    $ ./spec.sh smoke   # or other actions

"Wild tests" test the parser against code in the wild.  We don't have any
golden data to compare against, but whether the parse succeeds or fails is
useful for shaking out bugs, sort of like a fuzz test.

    $ ./wild.sh this-repo

This will run the parser on shell scripts in this repo, and put the output in
`_tmp/wild/oil-parsed`, which you can view with a web browser.

