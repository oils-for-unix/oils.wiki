
This document describes issues and notes on running OSH as Shell replacement in package building (either as /bin/bash and/or /bin/sh)

## Nixpkgs

[Oily Nixpkgs](https://github.com/Melkor333/oily-nixpkgs) is an attempt at replacing `bash` with Oils in the `stdenv`.

### Bugs/incompatibilities with nixpkgs (closed means it's fixed. TODO means there is a workaround in place)

- [x] [zulip](https://oilshell.zulipchat.com/#narrow/channel/307442-nix/topic/Replacing.20bash.20with.20osh.20in.20Nixpkgs.20stdenv/near/424259110), [PR](https://github.com/oils-for-unix/oils/issues/1884) - `"${a[@]+default}"` doesn't properly expand as bash
- [x] [zulip](https://oilshell.zulipchat.com/#narrow/channel/307442-nix/topic/Replacing.20bash.20with.20osh.20in.20Nixpkgs.20stdenv/near/430210973), [commit](https://github.com/oils-for-unix/oils/commit/efd5f56fcb7a5c0820db6eeac28001764e1d0cc1) -  `${mystr[@]}` errors (e.g. it's a string) are often silent in bash
- [x] [zulip](https://oilshell.zulipchat.com/#narrow/channel/307442-nix/topic/Replacing.20bash.20with.20osh.20in.20Nixpkgs.20stdenv/near/430274617), [commit](https://github.com/oils-for-unix/oils/commit/7842a6be6405614d8ff378bc158c87ad47260a4c) - `:&` and `;;&` in a `case` statement are missing in Oils
- [x] [zulip](https://oilshell.zulipchat.com/#narrow/channel/307442-nix/topic/Replacing.20bash.20with.20osh.20in.20Nixpkgs.20stdenv/near/430308529), [commit](https://github.com/oils-for-unix/oils/commit/fb0252162f6a72ac853987e4390de158f9195c9b) - `export x; x=(a b c)` fails as only strings can be exported
- [ ] [zulip](https://oilshell.zulipchat.com/#narrow/channel/307442-nix/topic/Replacing.20bash.20with.20osh.20in.20Nixpkgs.20stdenv/near/431453896) - `let` is not implemented
  - [ ] Workaround `(( EXPR )) | true`, path in oily-nixpkgs
- [ ] [zulip](https://oilshell.zulipchat.com/#narrow/channel/307442-nix/topic/Replacing.20bash.20with.20osh.20in.20Nixpkgs.20stdenv/near/431455011), [zulip thread](https://oilshell.zulipchat.com/#narrow/channel/307442-nix/topic/Assoc.20Array.20Quoting) - Oils requires quotes in certain assoc array expansions, e.g. `${myarr[a]-}` needs to be `${myarr['a']}` in Osh. See also [blog post](https://www.oilshell.org/blog/2016/10/20.html)
  - [ ] patch in oily-nixpkgs
- [ ] `[[ -v assoc[arr] ]]` failed silently. Fixed but need to find link in zulip
- [x] [zulip](https://oilshell.zulipchat.com/#narrow/channel/307442-nix/topic/Expected.20.29.2C.20got.20word.2ECompound), [gh issue](https://github.com/oils-for-unix/oils/issues/1906), certain `[[ ... =~ ... ]]` are a syntax err in Oils
- [x] [zulip](https://oilshell.zulipchat.com/#narrow/channel/307442-nix/topic/if.20.28.28.20.29.29.3B.20then.20token.20can't.20be.20used.20in.20prefix.20position), [commit](https://github.com/oils-for-unix/oils/commit/b8ec0f726c96cc34d696fcc0660e5b3138c87bc4) `if (( )); then` doesn't work on bash
   - sane alternative: `if (( 0 ));`
- [ ] [zulip](https://oilshell.zulipchat.com/#narrow/channel/307442-nix/topic/.28.28.28.20not.20parsed.20like.20bash) - `(( a ) b )` is parsed as arithmetic in Osh
ending in a syntax err instead of as nested subshells
   - Wontfix. [added to known differences](https://github.com/oils-for-unix/oils/commit/ed2e2ac0731158f32c346c0a7a6d28b36ca442db)
   - [ ] patch in oily-nixpkgs
- [zulip](https://oilshell.zulipchat.com/#narrow/channel/307442-nix/topic/mpfr.20package.20build.20failure.20-.20DLT_OBJDIR) Bug with `IFS=\`
   - [ ] TODO (fixed with `check_ifs_backshlash_broken=:`
- [ ] [zulip](https://oilshell.zulipchat.com/#narrow/channel/307442-nix/topic/read.20-u.20FD) `read -u $FD` is not implemented (fix: `read <&$FD`)
- [x] [zulip](https://oilshell.zulipchat.com/#narrow/channel/502349-osh/topic/Perl.20package.20build.20failure.20-.20Nix/with/508274956)  [commit](https://github.com/oils-for-unix/oils/commit/5fce0cee993d1bf10307c2f261a1e49e728dd9da) nested `make` in different directory fails with `Directory not found`

## Alpine

[Oily Pine](https://github.com/Melkor333/oily-pine) is an attempt at replacing `/bin/sh` and `/bin/bash` with Oils using the [package in testing](https://gitlab.alpinelinux.org/alpine/aports/-/blob/master/testing/oils-for-unix/APKBUILD?ref_type=heads) which provides packages `oils-for-unix-binsh` and `oils-for-unix-bash`.

### Bugs/incompatibilities with nixpkgs (closed means it's fixed. TODO means there is a workaround in place)

- [x] [zulip](https://oilshell.zulipchat.com/#narrow/channel/502349-osh/topic/Perl.20package.20build.20failure.20-.20Nix/with/508274956)  [commit](https://github.com/oils-for-unix/oils/commit/5fce0cee993d1bf10307c2f261a1e49e728dd9da) Repro of nested `make` in different directory fails with `Directory not found` found in nixpkgs
- [ ] [zulip](https://oilshell.zulipchat.com/#narrow/channel/502349-osh/topic/alpine.20build.20failures.20-.20.3Dword.20is.20not.20allowed/with/518837526) `=word` is a parsing error in OSH (should return `=word command not found` when executed - `shopt -s strict_eval` should be ysh only)

Related: [[Running ble.sh with OSH]]

