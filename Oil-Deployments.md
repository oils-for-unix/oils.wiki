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


### Naming Recommendations

* The package should be called `oil`
  * In the unlikely event that `oil` isn't available, use `oilshell` (which matches the domain name)
* The "oil" package will install binaries `osh` and `oil` in the `$PATH`.  Those are both symlinks to the same executable, in the style of busybox.
  * `osh` is very compatible with POSIX sh and bash, while `oil` flips some switches to make it a coherent new language.
* Description: *Oil is a Unix shell and programming language.  It's our upgrade path from Bash.*
* Longer Description:
  * `bin/osh` runs POSIX shell scripts and many bash scripts.  `bin/oil` is an improved shell language.



