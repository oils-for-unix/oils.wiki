Back to [[Interactive Shell]]

## Resources

- https://www.oilshell.org/release/latest/doc/headless.html
- *Shell as an Engine for a GUI or TUI*: https://github.com/oilshell/oil/issues/738
- web_shell prototype: https://github.com/subhav/web_shell/blob/master/command_server.sh
  - descriptor passing would be nice.  Uses LD_PRELOAD to trick bash into thinking it's running
    from a terminal.
- `#shell-gui` on Zulip has many discussions: https://oilshell.zulipchat.com/#narrow/stream/266977-shell-gui

## TODO

- write a loop `core/headless.py` that implements `--headless /tmp/oil-socket`
- figure out wire protocol.  Figure out return values.
  - command_server.sh uses  `read -r -d $'\0'` for input, a line of JSON for output






