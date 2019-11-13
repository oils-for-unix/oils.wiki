Back to [[Shell Autocompletion]]

Notes from discussion:

- `ls | grep` and `ls | wc -l` make sense because the second commands read from stdin, but `ls | ls`  doesn't.  But none of bash/zsh/fish understand that.

