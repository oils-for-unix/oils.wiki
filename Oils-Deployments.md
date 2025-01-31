This page is for linking to places where Oils is used, e.g. its packages on Linux Distros. Feel free to edit it!

## Warning: Two Tarballs

As of 2024, there is awkwardness related to the Python -> C++ transition. The Python tarball is packaged in more places, but the long term plan is for it to go away.

Eventually, we will only distribute the C++ tarball.

- The C++ tarball is `oils-for-unix-$VERSION`.
- The Python tarball is `oil-$VERSION`.

## Packages

Please package Oils!

### New "Oils for Unix" C++ Tarball

- DNF (Fedora/RHEL): [`dnf copr enable tkbcopr/oils-for-unix && dnf in oils-for-unix`](https://copr.fedorainfracloud.org/coprs/tkbcopr/oils-for-unix/)
- Homebrew: [`brew install oils-for-unix`](https://formulae.brew.sh/formula/oils-for-unix)
- Nix: [`pkgs.oils-for-unix`](https://github.com/NixOS/nixpkgs/blob/master/pkgs/by-name/oi/oils-for-unix/package.nix)
- Arch User Repository: [`pacman -U oils-for-unix-<version>-<architecture>.pkg.tar.zst`](https://aur.archlinux.org/packages/oils-for-unix)
  - Arch Wiki: <https://wiki.archlinux.org/title/Oil_Shell> (Outdated)
- Alpine Linux: [`echo https://dl-cdn.alpinelinux.org/alpine/edge/testing >> /etc/apk/repositories && apk add oils-for-unix`](https://gitlab.alpinelinux.org/alpine/aports/-/tree/master/testing/oils-for-unix/?ref_type=heads)
  - Optionally replace `/bin/sh`: `apk add oils-for-unix-binsh`
  - Optionally replace `/bin/bash`: `apk add oils-for-unix-bash`

### Old "Oil" Tarball (which includes CPython code)

This tarball is going away at some point. If you maintain these, please migrate to the "Oils for Unix" tarball!

- ~~Homebrew: [`brew install oil`](https://formulae.brew.sh/formula/oil)~~
- ~~Nix: [`pkgs.oil`](https://github.com/NixOS/nixpkgs/blob/master/pkgs/by-name/oi/oil/package.nix)~~
- Pacstall (Debian/Ubuntu): [`pacstall -I oil`](https://github.com/pacstall/pacstall-programs/blob/master/packages/oil/oil.pacscript)
- Void Linux: [`xbps-install oil`](https://github.com/void-linux/void-packages/blob/master/srcpkgs/oil)

## Build-from-source

You can only build from source on these platforms:

- Windows via [WSL](https://learn.microsoft.com/en-us/windows/wsl/about)

## Meta

* https://repology.org/project/oil-shell/versions

## Packaging Guidelines

See [[Oils Packaging Guidelines]]
