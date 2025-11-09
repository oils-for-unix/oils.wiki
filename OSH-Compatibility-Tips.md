## Atuin

Atuin works best in bash when using [ble.sh](https://github.com/akinomyoga/ble.sh) >= 0.4. So depends on [#653](https://github.com/oils-for-unix/oils/issues/653).

## starship

The minimal, blazing-fast, and infinitely customizable prompt for any shell.

https://github.com/starship/starship/issues/4628

Temporary workaround:
```sh
eval "$(starship init bash)"
```

## zoxide
[zoxide](https://github.com/ajeetdsouza/zoxide) is a smarter `cd` command. It remembers which directories you use most frequently, so you can "jump" to them in just a few keystrokes.

To start using zoxide, add the following to the <ins>**end**</ins> of `oshrc`:
```sh
eval "$(zoxide init posix --hook prompt)"
```

If you source the startup files of other shells, remove old entries such as
```sh
eval "$(zoxide init bash)"
```
