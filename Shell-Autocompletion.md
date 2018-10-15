Threads:

- [Survey: What shell completion scripts do you use?](https://lobste.rs/s/z96uyr/survey_what_shell_completion_scripts_do) (September 2018) -- started by Andy, 36 comments on lobste.rs

- [Subthread on Hacker News](https://news.ycombinator.com/item?id=18060916) -- people brought up argcomplete for Python, rs-clap for Rust, Language Server Protocol

- [Running Bash Completion Scripts with OSH](http://www.oilshell.org/blog/2018/10/10.html)
  - [lobste.rs comments](https://lobste.rs/s/mu9nc5/running_bash_completion_scripts_with_osh) -- Xiao (author of Elvish) and I discussed the possibility of shared completions.  Discussed the `git` use case.  Continued into e-mail thread (will summarize on Zulip)
    - [Using and Writing Completions in Elvish](https://zzamboni.org/post/using-and-writing-completions-in-elvish/)
  - [Reddit comments](https://www.reddit.com/r/oilshell/comments/9n7taq/running_bash_completion_scripts_with_osh/) -- zsh developer and author Oliver Kiddle (okapi-a) discussed the possibility of shared completions.  Continued into e-mail thread (will summarize on Zulip).  Goal: Get upstream authors to maintain completion scripts?
    - [Bash auto-completion in Clang](http://blog.llvm.org/2017/09/clang-bash-better-auto-completion-is.html) -- Oliver brought this up as an example of something limiting.  Doesn't take advantage of zsh features?

- [Release of OSH 0.6.pre5](http://www.oilshell.org/blog/2018/10/11.html) -- A long list of the things I had to do to emulate bash!  Not done yet.

### Things I've Learned about Shell Auto-Completion (So Far)

Here is a draft of an Oil blog post:

- bash and zsh "boiled the ocean" in parallel.
- zsh maintains its completions in-tree.  Bash is at least two different projects.
  - although there is also the zsh-completions and oh-my-zsh projects.
- bash does not use its own parser to figure out what the completion context is.  readline parses the line with COMP_WORDBREAKS.
- Not only that, but bash-completion disregards that, and reparses COMP_LINE.  bash is parsed in bash.
- bash dynamically greps the output of 'ls' and other commands for flag completion.
- git is the biggest completion by a factor of 2 in both bash and zsh.
- Some commands partially handle their own completion
  - npm
  - clang
  - `git --listcmds`
- Some Libraries handle their own completion.
  - python argparse
  - rust
  - google gflags ?
- Grammars / pure-declarative approaches are probably good enough for 90% of completions, but not the (IMO) most important use cases like `git`.
- Grammar-based approaches have been tried in the past
  - [mbrubeck/compleat on Github](https://github.com/mbrubeck/compleat)
  - https://github.com/grammy-org
- zsh has a nicer completion UI.
  - It gives you help for flags.  
  - It doesn't constantly redraw the line like readline! (argh)
- Thomas Ballinger (contributor to the BPython shell) has a [great blog](http://ballingt.com/blog/) about Terminals.
  - It's easier to draw stuff below the prompt than above the prompt.
                                                                                                                                                                                                                                                                                                                                                                                                                                                    
More                                                                                                                                                                                                                                          
---                                                                                                                                                                                                                                           
                                                                                                                                                                                                                                              
### zsh has a nicer completion UI                                                                                                                                                                                                             
                                                                                                                                                                                                                                              
                                                                                                                                                                                                                                              
### It's easier to draw stuff below the prompt than above the prompt.       

### Big questions

- Should we "boil the ocean" 0, 1, or N times?
  - 0: emulate bash
  - 1: share autocompletion among shells
  - N: everybody develops their own

- What would a shared completion API / protocol / grammar / data format look like?

### Links

- https://oilshell.zulipchat.com/ advantages:
  - Write async messages like e-mail, or chat synchronously in real-time.
  - Organize the conversation into threads (the git use case, grammars, Elvish design, etc.)
  - Markdown support for code examples
  - Notify via e-mail with @, but don't spam people's inbox with every message.
  - Public so new people can view the history (unlike e-mail / IRC)

