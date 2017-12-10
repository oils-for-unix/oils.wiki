Back to  [[Contributing]].

Spec Tests are written with the [[sh_spec.py|https://github.com/oilshell/oil/blob/master/test/sh_spec.py]] framework.  There are some comments at the top of that file.

### Quick Start

    $ ./spec.sh install-shells
    $ ./spec.sh smoke   # a single file -- look at the list of functions
    $ ./spec.sh all     # all in parallel

### Test-Driven Development

The idea behind the spec tests to **figure out how OSH should behave** (the spec) by taking an **automated survey** of the behavior of other shells.  I follow a test-driven process like this:

1. Write spec tests for a new feature.
1. Make the spec tests pass on every shell except OSH.  If shells differ in behavior, this may require annotations on the expected results.
   1. A given shell may not implement a feature.  For example, `bash` and `zsh` both implement the `dirs` builtin, but `mksh` and `dash` don't.
   1. Shells may implement the same feature differently.  For example, `pushd` in bash prints the stack to stdout, but `pushd` in `zsh` doesn't.
1. Write code in OSH to make the tests pass.

After step 2, all columns should be green or yellow, except OSH.  After step 3, the OSH column should be green or yellow as well.

### Notes

* Spec tests don't run in an isolated environment, but they should ([issue 42][]).  Right now I run them on Ubuntu 16.04.
* It's OK to check in tests that don't pass on OSH yet.  This helps because it specifies the behavior we want to implement.  However, spec tests should not be submitted until they are green/yellow on OTHER shells.  (They can be disabled if the feature isn't implemented at all in a shell.)
   * To prevent failing test runs, adjust `--allowed-failures` in `test/spec.sh`.  For example, `--allowed-failures 3`
 will make the `sh_spec.py` framework exit `0` if there are exactly 3 red failures in the OSH column.  We only releaes OSH when all spec tests exit `0`.


[issue 42]: https://github.com/oilshell/oil/issues/42

