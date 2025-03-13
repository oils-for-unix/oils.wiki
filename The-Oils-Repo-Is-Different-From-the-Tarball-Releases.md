(Back to [[Contributing]])

This page addresses common confusion with Oils.

- The git repo is hosted at - <https://github.com/oils-for-unix/oils>
- The **release** tarballs are hosted at <https://oils.pub/release/latest/> 

Their contents are very **different**:

- The git repo has **Python** source code.
- The `oils-for-unix` tarballs have (generated) **C++** source code.  There is no Python.


## FAQs

### How do I build a shell binary from the tarball?

See the instructions in [INSTALL.html](https://oils.pub/release/latest/doc/INSTALL.html).

### How do I build the tarball from the repo?

This build process is pretty involved, and changes from time to time.  It's **not** meant for end users.

Details:

- Oils developers should follow the instructions on the [[Contributing]] page.
- It  involves custom tools like Zephyr ASDL and mycpp.  mycpp is built on a specific version of the [MyPy](https://mypy-lang.org/) type checker.
- The [[Soil]] CI makes a tarball at **every commit**.  So we are sure it always works -- start with `soil/worker.sh` and the `cpp-tarball` job.


### I want to "bootstrap" Oils

Everything is open source, and you're welcome to try this.

However, I wouldn't recommend it as the first thing you do with the source of the Oils project.  People have tried before and gotten stuck!

A good first contribution would be to pick a bug from the [issue tracker](https://github.com/oils-for-unix/oils/issues).

### What should be improved about the tarball build?

As of March 2025, we shouldn't require root access for building "wedges", e.g. specific versions of re2c, Python 2, Python 3, etc.



