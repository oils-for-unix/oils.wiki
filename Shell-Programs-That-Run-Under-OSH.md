- [Success with Aboriginal, Alpine, and Debian Linux](http://www.oilshell.org/blog/2018/01/15.html)
- [Success With the Interactive Shell](http://www.oilshell.org/blog/2019/02/05.html) 
  - my fork of bash-completion (see [[How To Test OSH]])
  - git-prompt.sh, virtualenv
- The whole OSH release process

If you manage to run any scripts with OSH, edit this page!

Also see [Issue #161: Test OSH on Real Shell Scripts](https://github.com/oilshell/oil/issues/161)


### Ideas for Programs That Could Be Tested


- Shell scripts from any distro
  - Arch Linux and Gentoo use bash a lot, I believe
- Some interesting shell programs I found on lobste.rs / Reddit
  - https://github.com/trimstray/htrace.sh -- for HTTP/HTTPS troubleshooting
  - https://github.com/cfenollosa/bashblog -- static site generator
  - https://lobste.rs/s/v8kiyh/pranking_bash_binary -- these will probably test many corners of the hsell
  - https://news.ycombinator.com/item?id=19237527 -- *Enquire: Everything you wanted to know about your C compiler and machine*
  - https://warwick.ac.uk/fac/sci/statistics/staff/academic-research/firth/software/pdfjam/ - *PDFjam is a small collection of shell scripts which provide a simple interface to much of the functionality of the excellent pdfpages PDF file package*
  - https://news.ycombinator.com/item?id=18290344 -- *A terminal file manager written in bash*

### Libraries

- BATS test framework ([issue 238](https://github.com/oilshell/oil/issues/238))

### Interactive Programs

- nix-profile ?  You're supposed to `source` it, like you do with `bin/activate` in virtualenv.

### Virtual Machines

- `chsh` to OSH and try to boot Ubuntu or some other distro.

