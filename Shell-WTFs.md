- `getopts` builtin is implemented in all shells, but `OPTIND` is a global variable with wildly diverging behavior.  There's no reliable way to tell when it should be reset, because `getopts` is called in a loop.  This is a fundamental design flaw.
  - it also sets globals `OPTARG` and the second `opt` argument
- issue #3, arithmetic parsing at runtime

