(back: [[Interactive Shell]] / [[Headless Mode]])

Some Zulip threads

- [#shell-gui > Demo idea - Oils + nushell + new GUI terminal](https://oilshell.zulipchat.com/#narrow/channel/266977-shell-gui/topic/Demo.20idea.20-.20Oils.20.2B.20nushell.20.2B.20new.20GUI.20terminal/with/515204900)

## Demos

- [#shell-gui > HSP proof-of-concept](https://oilshell.zulipchat.com/#narrow/channel/266977-shell-gui/topic/HSP.20proof-of-concept/with/519513132)

### GUIs

Vibe-coded with Claude:

- [#shell-gui > Demo of Shell GUI with Copyable Blocks in PyQT](https://oilshell.zulipchat.com/#narrow/channel/266977-shell-gui/topic/Demo.20of.20Shell.20GUI.20with.20Copyable.20Blocks.20in.20PyQT/with/517869730)
- [#shell-gui > Demo of embedded terminal on GUI in Linux](https://oilshell.zulipchat.com/#narrow/channel/266977-shell-gui/topic/Demo.20of.20embedded.20terminal.20on.20GUI.20in.20Linux/with/511980293)


## Design 

### Comparisons

- [#shell-gui > Command Servers vs "Direct Warp Style"](https://oilshell.zulipchat.com/#narrow/channel/266977-shell-gui/topic/Command.20Servers.20vs.20.22Direct.20Warp.20Style.22/with/520318854)

### Features

- [#shell-gui > RPC mechanism for completion, history, and more](https://oilshell.zulipchat.com/#narrow/channel/266977-shell-gui/topic/RPC.20mechanism.20for.20completion.2C.20history.2C.20and.20more/with/518883654)
- [#shell-gui > HSP - REPLs within REPLs](https://oilshell.zulipchat.com/#narrow/channel/266977-shell-gui/topic/HSP.20-.20REPLs.20within.20REPLs/with/520231866)

#### Feature comparison

| Feature | readline | FANOS | Warp | DOMTerm | hsp [[1]](https://github.com/132ikl/hsp/)[[2]](https://git.ikl.sh/132ikl/hsp-rs/)
|-|-|-|-|-|-|
| command information (started, still running, stopped, last exit code, ...) | prompthacks | command stopped | ?? | ?? | yes
| completion | simple file/directory completion/shell integration | no | ?? | ?? | possible?
| history | yes | no | ?? | | yes, client-side
| clear separate stdin/stdout/stderr & per command | - | separate fds per command | - | prompthacks |yes
| multiplexing/concurrent processes/async? | no | yes | no? | ?? | no
| send signal to the command/current external process (ctrl+c) | yes | broken? | ?? | ?? | possible
| remote (e.g. via SSH/Socket/...) | yes | no | yes? | ?? | possible
| implementable in plain shell | no | no | yes? | no? | yes
| support PTY features (line modes, WINCH, tput, etc.) | - | yes | yes? | ?? | possible?
| Don't break any escape sequences | yes | yes | yes? | yes? | yes
| "nested" shells like `nix-shell`, `virtualenv`, new shell in a container, etc. | yes | possible | yes? | ?? | possible
| she-dot / seperate render | no | possible | no? | [insert html; `"\e]72;" html-text "\a"`](https://domterm.org/Wire-byte-protocol.html#Miscellaneous-sequences) | yes

## Case Studies

### Warp

- [#shell-gui > bash code injected by Warp and Jetbrains terminals](https://oilshell.zulipchat.com/#narrow/channel/266977-shell-gui/topic/bash.20code.20injected.20by.20Warp.20and.20Jetbrains.20terminals/with/502101383)
  - [#shell-gui > Warp "generators" run in background, are killed periodically](https://oilshell.zulipchat.com/#narrow/channel/266977-shell-gui/topic/Warp.20.22generators.22.20run.20in.20background.2C.20are.20killed.20periodically/with/519217582)
  - [#shell-gui > Warp/Jetbrains shell replies with Base 16 data wrapped in...](https://oilshell.zulipchat.com/#narrow/channel/266977-shell-gui/topic/Warp.2FJetbrains.20shell.20replies.20with.20Base.2016.20data.20wrapped.20in.2E.2E.2E/with/502114507)
- [#shell-gui > Warpified shells ignore bind key bindings](https://oilshell.zulipchat.com/#narrow/channel/266977-shell-gui/topic/Warpified.20shells.20ignore.20bind.20key.20bindings/with/520482262)

