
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
- Annotations like the pash and posh  optimizers use: <https://github.com/oilshell/oil/issues/867>

## Runtime Model

- `.fig` files could be pure declarative configuration.  Use the NullExecutor to evaluate ?
  - schema is optional?
- `.oil` files could be for when you have access to local I/O?
- or maybe it's a command line tool, like 
  - `fig eval config.oil`
  - `fig eval --allow-io process.oil`




