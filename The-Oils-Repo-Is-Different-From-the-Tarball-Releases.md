(Back to [[Contributing]])

This page addresses common confusion with Oils.

- The git repo is hosted at - <https://github.com/oils-for-unix/oils>
- The **release** tarballs are hosted at <https://oils.pub/release/latest/> 

Their contents are very different.

- The git repo has **Python** source code.
- The `oils-for-unix` release tarballs have (generated) **C++** source code.  There is no Python.


## FAQs

### How do I build the tarball from the repo?

This build process changes from time to time.  

The [[Soil]] CI makes a tarball at **every commit**, so it's the best documentation.  You can start with `soil/worker.sh` and the `cpp-tarball` job.

It is an involved process that involves custom tools like Zephyr ASDL and mycpp.  The latter is built on a specific version of the [MyPy](https://mypy-lang.org/) type checker.
