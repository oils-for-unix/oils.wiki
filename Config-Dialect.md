## Use Cases

- Configuring continuous builds: `.travis.yml`,  sourcehut, Github actions.  All these embed shell.
- Configuring containers: Docker files embed shell
- Configuring systems: Ansible, Puppet, etc. embed shell.
- Build dialect: for "declarative" dependency info
- Awk dialect: for columns and the schema
- Package managers: for declarative package metadata (Alpine is missing this in shell; Gentoo ebuilds are too; etc.)
- Annotations like the pash and posh  optimizers use: <https://github.com/oilshell/oil/issues/867>

## Slogans

- *YAML Is a Really Bad Syntax for a Shell Script*

