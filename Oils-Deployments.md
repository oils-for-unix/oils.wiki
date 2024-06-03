This page is for linking to places where Oils is used, e.g. its packages on Linux Distros.  Feel free to edit it!

## Warning: Two Tarballs

As of 2024, there is awkwardness related to the Python -> C++ transition.  The Python tarball is packaged in more places, but the long term plan is for it to go away.

Eventually we will only distribute the C++ tarball.

- The C++ tarball is `oils-for-unix-$VERSION`.
- The Python tarball is `oil-$VERSION`.


## New Oils for Unix C++ Tarball

- Homebrew: <https://formulae.brew.sh/formula/oils-for-unix>
- Nix: <https://github.com/NixOS/nixpkgs/blob/master/pkgs/by-name/oi/oils-for-unix/package.nix>

## Old "Oil" Tarball (which includes CPython code)

This tarball is going away at some point.

- Arch User Repository: <https://aur.archlinux.org/packages/osh/>
  - Arch Wiki: <https://wiki.archlinux.org/index.php/OSH>
- Homebrew: <https://formulae.brew.sh/formula/oil>
- Nix: <https://github.com/NixOS/nixpkgs/blob/master/pkgs/by-name/oi/oil/package.nix>
- Pacstall (Debian/Ubuntu): [`pacstall -I oil`](https://github.com/pacstall/pacstall-programs/blob/master/packages/oil/oil.pacscript)
- Void Linux: <https://github.com/void-linux/void-packages/blob/master/srcpkgs/oil/>
- Windows Subsystem for Linux (follow OSH install instructions): <https://msdn.microsoft.com/en-us/commandline/wsl/about>

### Meta

* https://repology.org/project/oil-shell/versions

### Packaging Guidelines

See [[Oils Packaging Guidelines]]
