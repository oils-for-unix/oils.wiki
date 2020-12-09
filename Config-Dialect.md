
## Slogans

- *YAML Is a Really Bad Syntax for a Shell Script*

## File Extension

- `.fig` ?  Continuing with the food theme. 

## Use Cases 

- Configuring continuous builds: `.travis.yml`,  sourcehut, Github actions.  All these embed shell.
- Configuring containers: Docker files embed shell
- Configuring and specifying system images: Ansible, Puppet, etc. embed shell.
- Build dialect: for "declarative" dependency info
- Awk dialect: for columns and the schema
- Package managers: for declarative package metadata (Alpine is missing this in shell; Gentoo ebuilds are too; etc.)
  - And express roughly the same thing as Nix expressions.  And Guix expressions, although they seem to use some nontrivial Guile language mechanisms.
- init daemons -- they need declarative metadata and shell scripts
- Annotations like the pash and posh  optimizers use: <https://github.com/oilshell/oil/issues/867>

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

