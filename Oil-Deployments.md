This page is for linking to places where Oils is used, e.g. its packages on Linux Distros.  Feel free to edit it!

As of 2024, there is a bit of awkwardness related to the Python -> C++ transition.  The Python tarball is packaged in more places, but the long term plan is for it to go away.

Eventually we will only distribute the C++ tarball.


## New Oils for Unix C++ Tarball

TODO: Please package Oils, and add to this list

## Old "Oil" Tarball (which includes CPython code)

This tarball is going away at some point.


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

### Packaging Guidelines

See [[Oils Packaging Guidelines]]
