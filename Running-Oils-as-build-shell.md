This document describes issues and notes on running Oils as Shell replacement in package building (either as /bin/bash or /bin/sh)

## Nixpkgs

[Oily Nixpkgs](https://github.com/Melkor333/oily-nixpkgs) is an attempt at replacing `bash` with Oils in the `stdenv`.

### Bugs Found with nixpkgs

- [ ] [PR](https://github.com/oils-for-unix/oils/issues/1884) `"${a[@]+default}"` doesn't properly expand as bash