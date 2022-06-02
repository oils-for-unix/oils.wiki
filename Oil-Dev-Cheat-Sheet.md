The [[Contributing]] page walks you through the dev tools.

Here is a list of commands I often run:

```
build/dev.sh all  # create the dev build

bin/osh -c 'echo hi'  # directly run dev build

test/unit.sh all  # run all Python unit tests

test/spec.sh smoke  # run a single test suite

test/spec.sh smoke -r 0 -v  # run a single test 

test/spec.sh osh-all  # run all OSH spec tests

test/spec.sh oil-all  # run all Oil spec tests
```

Static Checks

```
types/oil-slice.sh soil-run  # check types with MyPy

test/lint.sh soil-run  # Python linter (not fast!)
```

Oil-native

```
build/dev.sh oil-cpp  # translate Python to C++, and compile oil-native

_bin/cxx-dbg/osh_eval -c 'echo hi'  # directly run oil-native

build/native.sh compile-quickly  # if I just want to compile, and not translate (may change)

test/spec-cpp.sh run-with-osh-eval smoke  # run a single suite against oil-native

test/spec-cpp.sh run-with-osh-eval smoke -r 0 -v  # as above

test/spec-cpp.sh all  # run all OSH tests with C++
```


Related:

- [mycpp/README.md](https://github.com/oilshell/oil/blob/master/mycpp/README.md)
- [[Oil Native Quick Start]]
- [[Compiler Engineer Job]]
- [[Where Contributors Have Problems]]

