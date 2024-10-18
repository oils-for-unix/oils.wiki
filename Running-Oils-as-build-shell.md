This document describes issues and notes on running Oils as Shell replacement in package building (either as /bin/bash or /bin/sh)

## Nixpkgs

[Oily Nixpkgs](https://github.com/Melkor333/oily-nixpkgs) is an attempt at replacing `bash` with Oils in the `stdenv`.

### Bugs/incompatibilities found with nixpkgs

- [x] [zulip](https://oilshell.zulipchat.com/#narrow/channel/307442-nix/topic/Replacing.20bash.20with.20osh.20in.20Nixpkgs.20stdenv/near/424259110), [PR](https://github.com/oils-for-unix/oils/issues/1884) - `"${a[@]+default}"` doesn't properly expand as bash
- [x]  [zulip](https://oilshell.zulipchat.com/#narrow/channel/307442-nix/topic/Replacing.20bash.20with.20osh.20in.20Nixpkgs.20stdenv/near/430210973), [commit](https://github.com/oils-for-unix/oils/commit/efd5f56fcb7a5c0820db6eeac28001764e1d0cc1) -  `${mystr[@]}` errors (e.g. it's a string) are often silent in bash
