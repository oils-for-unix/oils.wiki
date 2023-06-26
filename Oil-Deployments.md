This page is for linking to places where Oil is used, e.g. its packages on Linux Distros.  Feel free to edit it!

- Arch User Repository: https://aur.archlinux.org/packages/osh/
  - Arch Wiki: https://wiki.archlinux.org/index.php/OSH
- Homebrew: https://formulae.brew.sh/formula/oil
- [Pacstall](https://github.com/pacstall/pacstall) (Debian/Ubuntu): [`pacstall -I oil`](https://github.com/pacstall/pacstall-programs/blob/master/packages/oil/oil.pacscript)
- Nix: https://github.com/NixOS/nixpkgs/tree/master/pkgs/shells/oil
- Void Linux: https://github.com/void-linux/void-packages/blob/master/srcpkgs/oil/
- Windows Subsystem for Linux (follow OSH install instructions) - https://msdn.microsoft.com/en-us/commandline/wsl/about


### Meta

* https://repology.org/project/oil-shell/versions

### Warning: Two Tarballs

We're switching from the Python tarball `oil-$VERSION` to the C++ tarball `oils-for-unix-$VERSION`.

Eventually the Python tarball will go away.

### Packaging Guide

* Please call the package `oils-for-unix`
* The `oils-for-unix` package will install the executable `oils-for-unix`
* It will also install symlinks `osh` and `ysh` to that executable, in the style of `busybox`.
  * `osh` is very compatible with POSIX sh and bash, while `ysh` flips some switches to make it a coherent new language.
* Description: *Oils is a Unix shell with JSON-compatible structured data.  It's our upgrade path from bash to a better language and runtime.*
* Longer Description:
  * `bin/osh` runs POSIX shell scripts and many bash scripts.  `bin/ysh` is an improved shell language.

