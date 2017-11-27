[[OSH Parser]]

### Log

This section is a record of how OSH was optimized.

- 0.2.alpha1 -- fake release to measure parsing speed
- 0.2
  - here doc optimization
- 0.3
  - added

### Discarded Ideas

Because these are FAQs:

- PyPy (measured)
- Cython (not measured, but discarded in principle)

### Optimization Ideas

- ASDL could be C extension instead of Python
- Coalescing tokens more aggressivley -- will save space
- combine span and token structs.

### Benchmarks

- Python heap stats (revive "pry")





