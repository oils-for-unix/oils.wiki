This page accompanies the [0.6.pre15 release](//oilshell.org/release/0.6.pre15/).

### Instructions

- `osh` behaves just like `/bin/bash`:
  - `osh -c 'echo hi'`
  - `osh myscript.sh`
  -  Or `source myprog.sh` within OSH.
  - etc.

- The startup file is `~/.config/oil/oshrc`
- Clone our temporary fork of the bash-completion project: https://github.com/oilshell/bash-completion

### Useful Features for Testing

- OSH_HIJACK_SHEBANG
- `--debug-file`
  - Also see [[Debugging Completion Scripts]]


