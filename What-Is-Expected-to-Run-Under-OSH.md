See also:

- [[How To Test OSH]]

**Batch** shell programs generally run under OSH unmodified.  See [[Shell Programs That Run Under OSH]].

**Interactive** scripts like `.bashrc` often don't run without modifications.  However, I **do** share my `.bashrc` and `oshrc`, so it can work.

Common issues:

* `BASH_VERSINFO` checks should be removed.  We don't emulate a specific version of bash.  Note that
   [[Feature Detection Is Better than Version Detection]] (if you want to write portable scripts)
* ~~missing `shopt` options like `checkwinsize`~~  (2/2020: we stubbed these out)

