[[Project Goals]]


* Research for Oil: [[How Interactive Shells Work]]
* [[Testing the Interactive Shell]] -- for Oil Releases
* [[Alternative Shells]] -- a big list
* [[Headless Mode]] (2021)
* [[Headless Shell Protocol]] (2025)

### Other Collections of Links

* http://evmar.github.io/smash/related.html

### Terminal Enhancements

- Support / Arguments about Hyperlinks in Terminals: <https://gist.github.com/egmontkob/eb114294efbcd5adb1944c9f3cb5feda>

### Rich Command Shells

- [[Rich Command Shells|http://waywardmonkeys.org/2014/10/10/rich-command-shells]] ([[Hacker News Comments|https://news.ycombinator.com/item?id=8436309]]) -- Nice article with screenshots!
- [[pigshell|http://pigshell.com/v/0.6.4/]] ([[Github repo|https://github.com/pigshell/pigshell]]) -- "unix the web".  Type "cat /usr/doc/README.html" there.  Pretty interesting.
- [Xiki](http://xiki.org/) / <https://github.com/trogdoro/xiki> -- nice screencast.  You can interactively navigate the output of "ls".  This project actually had a Kickstarter campaign, although some people seem to [[complaining about the lack of status updates|https://groups.google.com/forum/#!topic/xiki/JNDedZmRr-Q]].

### Rich Terminals

- <https://domterm.org/> -- *A terminal emulator based on web technologies. Beyond solid xterm compatibility, it supports powerful features for REPL (read-eval-print-loop) consoles: Application output can have images, rich text, and links, with structure-based line-breaking (pretty-printing), and folding.*
- [hyper](https://hyper.is) (<https://github.com/vercel/hyper>) *A Terminal Built on Web Technologies*.  Built with Electron.
- [[TermKit|https://github.com/unconed/TermKit]] -- Interesting but defunct project that makes the Unix paradigm graphical.
- [[Terminus: A Terminal Supporting Inline HTML|https://github.com/breuleux/terminus]]
- [[Schirm|https://github.com/hoeck/schirm]] -- nice screenshot / animation
- [[Rat|https://www.reddit.com/r/commandline/comments/75ezf1/rat_compose_shell_commands_to_build_interactive/]] -- *Compose Shell Commands to Build Interactive Terminal Applications*.  Uses `git log` as an example.

### Models for Integrating Commands and Graphics

- [repl.it: CLUI: Building a Graphical Command Line](https://blog.repl.it/clui) ([Comments](https://news.ycombinator.com/item?id=22498665)) -- decision tree of commands, autocomplete, auto-generated UI, construct commands with mouse too
- [[Oberon|http://ignorethecode.net/blog/2009/04/22/oberon/]] -- An operating system that more tightly integrated text and graphics
- [[A Tour of Acme|https://research.swtch.com/acme]] -- Acme was inspired by Oberon.
- [[Integrated development window manager|http://acha.ninja/integrated_development_window_manager.html]] -- A simple
  shell script.
  - https://github.com/andrewchambers/godothecorrectthing
- [[guish|https://github.com/williamcotton/guish]] - *Write shell pipelines at the command line with a GUI editor* - [HN comment](https://news.ycombinator.com/item?id=40887651)

### Writing User Interfaces in Shell

- [The Ultimate Guide to Terminal User Interfaces in PowerShell](https://blog.ironmansoftware.com/tui-powershell/)
- `ble.sh` from [[How Interactive Shells Work]]

### Non-ANSI Terminal Emulators

- [saneterm](https://github.com/nmeum/saneterm) - Modern line-oriented terminal emulator without support for TUIs.
- Similar to using an Emacs buffer as a terminal emulator


### IDEs

- [[RStudio|https://www.rstudio.com/products/rstudio/features/]] -- Has a REPL and different types of panes for displaying an interacting with data.  Notably, the entire IDE runs on the desktop and it runs in a browser.  I think this is done with Google Web Toolkit.
  - Oil will borrow the model of R data frames (as well as borrowing from enhancements like dplyr, data.table)


### Protocols

- List of [[Jupyter Kernels|https://github.com/jupyter/jupyter/wiki/Jupyter-kernels]] -- how do they work?  There is a bash kernel.  How does it do completion?  What hooks does oil need to support kernels?
  - [[IBash Notebook|http://jeroenjanssens.com/2015/02/19/ibash-notebook.html]] -- Has the ability to
    display images inline with the `display` command.  Two problems: buffering, and
    interacting with REPLs you spawn.  These seem like pretty big problems.
- Microsoft's [[Language Server Protocol|https://github.com/Microsoft/language-server-protocol]]
  - [[Protocol History|https://github.com/Microsoft/language-server-protocol/wiki/Protocol-History]] -- Is this suitable for shell?  Oil will have functions, so at the very least we want to complete function arguments, as well as command line arguments.  I think common queries are for declarations and uses, which apply in big shell programs as well.

### JavaScript Libraries for the Browser

- [[TerminalJS|http://dailyjs.com/2015/01/22/terminaljs/]] -- Terminal emulator in JavaScript

### Implementation Issues

- [Two Types of Command Line Interfaces](https://ballingt.com/rich-terminal-applications/) by Thomas Ballinger
  - [Richer Terminal Applications](https://ballingt.com/rich-terminal-applications-2/)
- [[Buttery Smooth Emacs|https://www.facebook.com/notes/daniel-colascione/buttery-smooth-emacs/10155313440066102/]] -- nice observations about legacy architectural decisions and fixes for them!
- [[Adventures in Terminal Emulators|http://neugierig.org/software/blog/2016/07/terminal-emulators.html]] -- terminal emulators involve parsing, keyboard/graphics, and Unix/libc interaction
- [[Typing with Pleasure|https://pavelfatin.com/typing-with-pleasure/#machine-side]] -- Nice article about typing latency.  I can feel the difference in typing latency when I hit Ctrl-Alt-F1 for a text mode terminal vs. when I'm in an Ubuntu desktop, and especially a web browser.
- [[Terminal and Shell Performance|https://news.ycombinator.com/item?id=14798211]] -- Latency distribution for different terminal emulators.  How did he measure it?

### Essays / Articles

[[Learning from Terminals to Design the Future of User Interfaces|https://news.ycombinator.com/item?id=13733777]] -- I agree with almost all these ideas.  Current UIs are bloated and slow.  Terminals are good but limited.  They need graphics, images, tables, mouse interactivity, etc.


### Projects

- [haberman/vtparse Terminal Parser](https://github.com/haberman/vtparse)
- [[AWS Shell – An integrated shell for working with the AWS CLI - Hacker News|https://news.ycombinator.com/item?id=10803698]] 
  - *I'm not sure if this particular tool makes use of it but saws uses the python-prompt-toolkit* - https://github.com/jonathanslenders/python-prompt-toolkit
  - This is interesting, although shoul should interactivity be built into the shell itself.  Programmability of Python is a plus.

- [[tmux-xpanes|https://github.com/greymd/tmux-xpanes]] - *Awesome way to create multiple tmux panes.* - Interesting idea.  Like a graphical xargs.


