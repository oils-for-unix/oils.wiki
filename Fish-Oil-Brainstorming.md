Notes from https://gitter.im/fish-shell/fish-oil   so I don't forget

## Problems with Global State



### File Descriptors

- Solutions:
  - fish can do the dup() dance on all its open files, to move it above FD 100
  - Oil could disallow `echo 1>&3` 


### Signal Handlers

- Oil still needs this ported to C++

### Threads

- fish "front end" uses threads for multiple things.  Oil backend will not.

> fish shell uses threads to support interactive features, like syntax highlighting, and also when writing output. For example in a command like echo $var | cat fish will spawn a thread to write the output of echo to cat.

