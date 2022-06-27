The [[Contributing]] page walks you through the dev tools.

Here is a list of commands I often run.

## Oil in Python

```
build/dev.sh all  # create the dev build

bin/osh -c 'echo hi'  # directly run dev build

test/unit.sh all  # run all Python unit tests

test/spec.sh smoke  # run a single test suite

test/spec.sh smoke -r 0 -v  # run a single test 

test/spec.sh osh-all  # run all OSH spec tests

test/spec.sh oil-all  # run all Oil spec tests
```

## Static Checks

```
types/oil-slice.sh soil-run  # check types with MyPy

test/lint.sh soil-run  # Python linter (not fast!)
```

## oil-native (C++)

```
build/dev.sh oil-cpp  # translate Python to C++, and compile oil-native

_bin/cxx-dbg/osh_eval -c 'echo hi'  # directly run oil-native

ninja _bin/cxx-dbg/osh_eval  # just compile, don't translate

ninja _bin/cxx-opt/osh_eval.stripped  # compile optimized build

# NOTE: we should unify everything with Ninja, see bug #1173 

build/native.sh compile-quickly  # compile quickly with a copy of Clang

test/spec-cpp.sh run-with-osh-eval smoke  # run a single suite against oil-native

test/spec-cpp.sh run-with-osh-eval smoke -r 0 -v  # as above

test/spec-cpp.sh all  # run all OSH tests with C++

test/lint.sh format-oil  # reformat the C++ code.  'git diff' to see the result.
                         # requires Clang from soil/deps-binary.sh download-clang
```

## mycpp

```
cd mycpp  # important
./build.sh all-ninja  # run all test cases.  Look for output in _ninja

# Run an individual task.  The task file is "demanded" to run the examples/length.py file.
# TODO: Could improve this.  Relies on PYTHONPATH

rm _ninja/tasks/test/length.py.task.txt 
ninja _ninja/tasks/test/length.py.task.txt 
```

### Wart: Run Scripts From Repo Root, Except for `mycpp`

- You should generally run `test/spec.sh smoke`, not `cd test; ./spec.sh smoke`.  The latter will **not** work!
- However `mycpp` is unfortunately an exception!
  - You should do `cd mycpp; ./build.sh all-ninja`



Related:

- [mycpp/README.md](https://github.com/oilshell/oil/blob/master/mycpp/README.md)
- [[Oil Native Quick Start]]
- [[Oil Dev Tips]]
- [[Compiler Engineer Job]]
- [[Where Contributors Have Problems]]


