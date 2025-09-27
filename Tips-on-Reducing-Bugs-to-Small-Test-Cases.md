How can we find bugs more efficiently with `regtest/aports`?  

- [[Process Tracing Tips and Tools]]
- Markdown doc in the repo: [regtest/aports.md](https://github.com/oils-for-unix/oils/blob/master/regtest/aports.md)
  - TODO: maybe we should move that doc to this wiki page

## Top Level Commands

This is documented in `regtest/aports-run.sh`

Build package with overlayfs:

    regtest/aports-run.sh build-package-overlayfs osh-as-sh userspace-rcu

Add the INTERACTIVE=1 flag to drop into a shell:

    INTERACTIVE=1 regtest/aports-run.sh build-package-overlayfs osh-as-sh userspace-rcu


