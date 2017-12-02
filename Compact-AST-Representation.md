
### Compact AST Representation

- Oil Blog Post: [[What is oheap?|http://www.oilshell.org/blog/2017/01/09.html]]
  - TODO: publish stats
- Reddit Thread: [[Representing ASTs as byte strings with with small integers rather than pointers|https://www.reddit.com/r/ProgrammingLanguages/comments/79fkpu/representing_asts_as_byte_strings_with_with_small/]]
- Ken Thompson's postfix encoding for regexes (no pointers) is mentioned here: https://swtch.com/~rsc/regexp/regexp1.html
- paper on on totally recompiling the code to make it a linear pass.


### Compressed Pointers

This is related: more general, but more complex.

- [[Transparent Pointer Compression for Linked Data Structures by Lattner, Adve|https://www.reddit.com/r/ProgrammingLanguages/comments/79q5jq/transparent_pointer_compression_for_linked_data/]] -- divide address in to 4 GiB pools so that internal pointers are 32-bit.
- [[Jai Demo: Relative Pointers|https://www.reddit.com/r/programming/comments/6d9usf/jai_demo_relative_pointers/]]


