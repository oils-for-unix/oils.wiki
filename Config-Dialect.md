## Slogans

- *YAML Is a Really Bad Syntax for a Shell Script*
- *Oil Adds the Missing Declarative Part to Shell*
- The COWS Pattern: *Configuration in Oil Without Side Effects* (or sometimes WITH side effects!)
  - (Turing completeness and side effects are confused, e.g. by Dhall)

## File Extension

- `.hay` ?  Hay Ain't YAML

## Design Questions

- Do we need nested definitions of "hay" procs?  Dialects within dialects?
  - or is it a flat namespace?
  - or a compromise is that it can be nested, but the **evaluation** can be flat


## Use Cases 

Each one is a mix of declarative (key-value pairs) and imperative (shell code)

### Build systems

- Particularly generating **Ninja** files.  Because you need it for the repo, and it's an easier way of unifying shell and make
  - note: does this just print to stdout immediately?  it's not generating structured data?
  - existing: cmake, etc.

### Distro Package Definitions

- Debian -- mish-mash of text files and shell
- Arch Linux -- shell
- Alpine Linux -- shell where they try to parse shell in shell!  (similar to bash auto-completion)
- Nix -- custom language
- Guix -- Guile scheme
- Gentoo -- ebuilds Python

### Init Daemon Service Definition

- systemd -- custom language that embeds shell
- What does upstart, etc.? use
- sysvinit is shell scripts with special names -- metadata and names.

### Cluster Task Config

- Kubernetes Config 
  - YAML
  - similar to Borg config

### App Server Configuration

Difference: These probably **don't have shell** ?  They don't shell out as far as I know.  But maybe they can use key-value pairs.


- Nginx config
  - custom language, which inspired UCL / HCL
- Bind DNS?

### CI Services

- travis YAML
- sourcehut  YAML
- Github Actions YAML
- Gitlab CI YAML

### Containers Provisioning (both build and runtime)

- Custom Dockerfile DSL with shell 

### VM and infrastructure provisioning

- Ansible (Python?)
- Chef / Puppet (Ruby?)
- Vagrant VM build
  - Ruby DSL

### Data Structures / DSLs

- SVG DSL ?
- Graphviz?

### Languages (not platforms)

- Awk (predicate / action)
- Find (predicate / action)
- Make (graph
- lexers / parsers
  - re2c, yacc, etc .
- Stretch:
  - schema languages (protobuf, ASDL) -- this could cause nesting?
    - ASDL in Oil / Tea would be cool but I think it requires custom syntax ... for type definitions
  - State machine dialects?
    - P language?
  - Annotations like the pash and posh optimizers use: <https://github.com/oilshell/oil/issues/867>

## Summary of Use Cases by Existing Language

- Custom languages
  - CMake
  - Starlark for Bazel, etc.
  - Nix
  - Nginx
- YAML
  -  all CI services and Kubernetes
- Ruby and Python
  - Chef / Puppet / Ansible
- Mix of shell and tiny files / comments / hacks
  - Linux distros


## Comments That Add Color

- Syntax for Oil Blocks: <https://news.ycombinator.com/item?id=24945449>
- Syntax for Oil Blocks: <https://lobste.rs/s/6oxpe3/s_lot_yaml#c_mje209>
- On the "turing complete" issue: <https://lobste.rs/s/gcfdnn/why_dhall_advertises_absence_turing>
- Thread on Tcl: <https://oilshell.zulipchat.com/#narrow/stream/202008-oil-documentation/topic/Data.20Definition.20and.20Code.20Generation.20in.20Tcl> (requires login)


## Runtime Model

- `.fig` files could be pure declarative configuration.  Use the NullExecutor to evaluate ?
  - schema is optional?
- `.oil` files could be for when you have access to local I/O?
- or maybe it's a command line tool, like 
  - `fig eval config.oil`
  - `fig eval --allow-io process.oil`
- Idea: Can pure fig run in the original seccomp(0) ?  Just stdin/stdout and stderr?


## Alternatives / Comparisons

- Data: YAML, Toml, JSON, etc.
- Macro languages: Go templates, m4, etc.
- Structured Languages: HCL, Cue, Jsonnet, Dhall, etc.
- Internal DSLs: Ruby in Chef/Vagrant, Python in Ansible/Puppet, etc.


## Concrete Examples of Configuraiton + Shell

- <https://github.com/DanySpin97/tt/blob/master/examples/mount-fstab>
- <https://github.com/shazow/shazow.net/blob/master/.github/workflows/publish.yml>
  - from <https://lobste.rs/s/oeelem/using_github_issues_as_hugo_frontend_with>


## Appendix: Oil Builtins  Using Blocks (not config)

- fork, forkwait, cd
- shopt, shvar
- push-registers
- try
- argparse, describe
