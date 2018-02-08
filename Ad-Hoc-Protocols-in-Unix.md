Related: [[Unix Tools]]

### Data / "microformats"

- shebang lines: recognized by the kernel
- gF in Vim recognizes filename and line number!
- /* vim */ options
- yacc, in y.tab.c output: 
  * `#line 407 "/usr/homes/chet/src/bash/src/parse.y" /* yacc.c:1646  */`
  * this appears to be recognized by code coverage reporting tools?  They show parse.y output.
- various "text files" in `/proc` on Linux

### Code over Pipes

- `eval $(ssh-agent)`
- `gcc -M` sends a Makefile fragment