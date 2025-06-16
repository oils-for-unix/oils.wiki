## Issues

- mycpp Modules
  - and refactoring to modules: the C++ build should have a pure "liboils" + the Unix I/O
- Zephyr ASDL subtyping - multiple inheritance, **graph-shaped** type relationships
- mycpp: classes with single inheritance should be easy
- Garbage Collection
  - `Rc<T>` is possible, but probably not fast, and would leak cycles
  - I would start out with Arena
  - maybe do OHeap-like "data-oriented design" - [[Compact AST Representation]]
  - later: copying collector


## Related

[[Oils for Windows]]

[[Rewriting YSH Only in Rust]]

