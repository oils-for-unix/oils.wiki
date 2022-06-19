"Implementer lore" means "programming techniques that are only in a few experienced people's heads!" 

It's not in textbooks.  I've found that there is a lot of it with respect to implementing garbage collectors.  The algorithms are one thing, but there are many nontrivial problems in the implementation.  It interacts with the host language a lot, which is usually C, C++, or Assembly.

This page is freely **editable**.


- Mozilla SpiderMonkey: [Clawing Our Way Back to Precision](https://blog.mozilla.org/javascript/2013/07/18/clawing-our-way-back-to-precision/) (2013)
  - [SpiderMonkey GC Rooting Guide](http://udn.realityripple.com/docs/Mozilla/Projects/SpiderMonkey/GC_Rooting_Guide)
- v8 Blog: [High-performance garbage collection for C++](https://v8.dev/blog/high-performance-cpp-gc) (May 2020)
- HHVM: [On Garbage Collection](https://hhvm.com/blog/431/on-garbage-collection) (2012)
  - *The second, more serious problem that we run into here is root-finding. In my description above, I made HHVM’s root set sound simple (stack, locals, globals) but the reality is quite a bit more complicated than that.*
- [Implementing a Garbage Collector in C++](https://mras0.github.io/mjs/doc/gc/initial.html) -- about mjs, a JavaScript interpreter
- [Lock-free Concurrent Garbage Collector for C++](https://old.reddit.com/r/cpp/comments/uyygvb/lockfree_concurrent_garbage_collector_for_c/)
- [High Performance Garbage Collection in Rust](https://github.com/elliottslaughter/rust-gc-talk) from Elliot Slaughter


Lore on another topic: [[Implementing Debuggers]]


