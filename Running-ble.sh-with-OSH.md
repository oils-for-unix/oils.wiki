
Related: [[How Interactive Shells Work]] - <https://github.com/akinomyoga/ble.sh>

This is [issue #653](https://github.com/oilshell/oil/issues/653), in particular [the list of tasks in this comment](https://github.com/oilshell/oil/issues/653#issuecomment-599227422).

### Bugs Found by Running Ble.sh

- [X] [Zulip](https://oilshell.zulipchat.com/#narrow/stream/121540-oil-discuss/topic/.5Creturn.200.20doesn't.20work) 49. BUG `\return 0` doesn't work (Refs: [#2228](https://github.com/oils-for-unix/oils/issues/2228))
- [ ] [#1069](https://github.com/oils-for-unix/oils/issues/1069#issuecomment-2676227009) 53. BUG: `a[1 + 1]=2`, etc. fails

### Features Needed to Run Ble.sh

- [ ] [#647](https://github.com/oilshell/oil/issues/647) NYI: `declare -p`, etc.
  - [x] `declare`, `declare -p`  ([#671](https://github.com/oilshell/oil/issues/671))
  - [ ] `declare -f`, `type function` ★
  - [ ] `trap`, `trap -p`
- [ ] [#653](https://github.com/oilshell/oil/issues/653#issuecomment-599222774) 16. NYI: `read -t timeout` / `builtin sleep` [#684](https://github.com/oilshell/oil/issues/684)
- [ ] [#680](https://github.com/oilshell/oil/issues/680) `trap -l`
- [ ] [#653](https://github.com/oilshell/oil/issues/653#issuecomment-609458027) 19. NYI: let ([#622](https://github.com/oilshell/oil/issues/622))
- [ ] [#653](https://github.com/oilshell/oil/issues/653#issuecomment-611830373) 28. NYI: `declare -iluc` and flags `iluc` in `${var@a}`
- [ ] [#653](https://github.com/oilshell/oil/issues/653#issuecomment-611830373) 32. NYI: `LC_CTYPE` (or Binary manipulations) ([#527](https://github.com/oilshell/oil/issues/527) and [#529](https://github.com/oilshell/oil/issues/529))
- [ ] [#1069](https://github.com/oilshell/oil/issues/1069#issuecomment-1547022364) 39. NYI: `EPOCHREALTIME`, `SECONDS`, and other dynamic variables
- [ ] [#1069](https://github.com/oilshell/oil/issues/1069#issuecomment-1547033619) 40. BUG: `a=(declare v); "${a[@]}"` fails
- [ ] [#1069](https://github.com/oils-for-unix/oils/issues/1069#issuecomment-2692737256) 59. Assigning Str to BashArray/BashAssoc removes BashArray/BashAssoc

### Others

- [ ] [#654](https://github.com/oilshell/oil/issues/654) DOC: redefinable builtins?
- [ ] [#653](https://github.com/oilshell/oil/issues/653#issuecomment-609516596) 24. COMPAT/ERRMSG: Oil tries to execute the first path in PATH for an empty command ([#690](https://github.com/oilshell/oil/issues/690))
- [ ] [#653](https://github.com/oilshell/oil/issues/653#issuecomment-611830373) 35. COMPAT: Oil session closed by `exec non-existent-command`

### Completed
- [x] [#2197](https://github.com/oils-for-unix/oils/pull/2197), [#2299](https://github.com/oils-for-unix/oils/pull/2299), [#2306](https://github.com/oils-for-unix/oils/pull/2306) `bind -x` to get user input. 
- [x] [#1069](https://github.com/oils-for-unix/oils/issues/1069#issuecomment-2676227009) 52. BUG: `\builtin local v=1` fails (Refs: [Zulip](https://oilshell.zulipchat.com/#narrow/channel/121540-oil-discuss/topic/builtin.20local.20in.20eval.20doesn't.20work/near/448190466))
- [x] [#1069](https://github.com/oils-for-unix/oils/issues/1069#issuecomment-2692687254) 56. BUG: `declare -p unset` does not print any error message
- [x] [#1069](https://github.com/oils-for-unix/oils/issues/1069#issuecomment-2692687254) 57. BUG: variable v is invisible after `IFS= eval 'local v=...'`
- [x] [Zulip](https://oilshell.zulipchat.com/#narrow/stream/384942-language-design/topic/Other.20BashArray.2FBashAssoc.20compatibility.20issues.20-.20ble.2Esh) 45. NYI sparse array ([List of related pull requests](https://github.com/oils-for-unix/oils/pulls?q=is%3Apr+is%3Aclose+author%3Aakinomyoga+SparseArray))
- [x] [#1069](https://github.com/oils-for-unix/oils/issues/1069#issuecomment-2676242763) 54. BUG: `shopt -u expand_aliases` fails and stops execution (fix [`24146f4b`](https://github.com/oils-for-unix/oils/commit/24146f4b0a223354c5f2e42e59cad00358ff82a5))
- [x] [#1069](https://github.com/oils-for-unix/oils/issues/1069#issuecomment-2676695101) 55. BUG: 1.1 GB memory use with `eval_unsafe_arith` ([#2263](https://github.com/oils-for-unix/oils/issues/2263), Fix: [#2268](https://github.com/oils-for-unix/oils/pull/2268))
- [x] [#653](https://github.com/oilshell/oil/issues/653#issuecomment-609516596) 22. COMPAT: `builtin declare` doesn't work ([#654](https://github.com/oilshell/oil/issues/654))
- [x] [#1069](https://github.com/oils-for-unix/oils/issues/1069#issuecomment-2692703567) 58. BUG: `mapfile -t` stops reading the input with an empty line ([#2287](https://github.com/oilshell/oil/issues/2287), fix [`6431d76`](https://github.com/oils-for-unix/oils/commit/6431d76a4d3eb9158f60cafe581b13944d359081))
- [x] [#652](https://github.com/oilshell/oil/issues/652) CONSISTENCY: Check `declare -A d=([k]=v)` (became irrelevant since InitializerList is implemented in [#2279](https://github.com/oils-for-unix/oils/pull/2279))

<details>
<summary>≦ 2024</summary>

### Bugs

- [x] [#653](https://github.com/oilshell/oil/issues/653#issuecomment-611830373) 29. BUG: Cannot parse `${arr[@]::}`
  - Fix [#725](https://github.com/oilshell/oil/pull/725) (Rejected)
  - [#nix &gt; if (( )); then token can't be used in prefix position - Oils - Zulip](https://oilshell.zulipchat.com/#narrow/stream/307442-nix/topic/if.20.28.28.20.29.29.3B.20then.20token.20can't.20be.20used.20in.20prefix.20position)
  - [#oil-discuss &gt; ${arr[@]::} in bash - is it documented? - Oils - Zulip](https://oilshell.zulipchat.com/#narrow/stream/121540-oil-discuss/topic/.24.7Barr.5B.40.5D.3A.3A.7D.20in.20bash.20-.20is.20it.20documented.3F)
  - [`b8ec0f72`](https://github.com/oilshell/oil/commit/b8ec0f726c96cc34d696fcc0660e5b3138c87bc4), [`2b679882`](https://github.com/oilshell/oil/commit/2b679882642868557ae4483e8128853511c12aa1), [`986a39e0`](https://github.com/oilshell/oil/commit/986a39e09d963cb741acd25a6328892bd7e275ad)
- [x] [#1069](https://github.com/oilshell/oil/issues/1069#issuecomment-1009741234) 38. Regression `${var@a}` with compat_array (Fix [`9559c8ad`](https://github.com/oilshell/oil/commit/9559c8ad3aaada39c5cf293b0842e6e2b35566f8))
- [x] [#1069](https://github.com/oilshell/oil/issues/1069#issuecomment-1547046196) 41. BUG: `[[ -c /dev/null ]]` fails in C++ version (fix [#1618](https://github.com/oilshell/oil/issues/1618))
- [x] [#1069](https://github.com/oilshell/oil/issues/1069#issuecomment-1548924974) 42. BUG: `osh -c 'read -d :'` fails in the C++ osh (not in the Python osh) (Fix [#1629](https://github.com/oilshell/oil/issues/1629))
- [x] [#1069](https://github.com/oilshell/oil/issues/1069#issuecomment-1548924974) 43. BUG: `shopt -u expand_aliases` fails in scripts sourced with arguments (Fix [#1628](https://github.com/oilshell/oil/issues/1628))
- [x] [Zulip](https://oilshell.zulipchat.com/#narrow/stream/121540-oil-discuss/topic/Integer.20truncation.20bugs) 46. BUG(c++) ((1<<32)) fails (Fix [`c84c4054`](https://github.com/oilshell/oil/commit/c84c4054e3923ee1322d7c89b7b125a97222a1d8))
- [x] [Zulip](https://oilshell.zulipchat.com/#narrow/stream/121540-oil-discuss/topic/Integer.20truncation.20bugs) 47. BUG(c++) printf %d $((1<<31)) fails (Fix [`c26d3202`](https://github.com/oilshell/oil/commit/c26d3202e2dadd44f0c3b098b15d3361eb89332d))
- [x] [Zulip](https://oilshell.zulipchat.com/#narrow/stream/121540-oil-discuss/topic/osh.20-c.20'echo.20.24.28.28arr.5B0.5D.29.29'.20fails) 48. BUG osh -c 'echo $((arr[0]))' fails (Fix [`435acd16`](https://github.com/oilshell/oil/commit/435acd16ba899702586c8476a01958f98962dccf))
- [x] [Zulip](https://oilshell.zulipchat.com/#narrow/stream/121540-oil-discuss/topic/builtin.20local.20in.20eval.20doesn't.20work) 50. BUG local in eval doesn't work (Fix [`c3eee5fd`](https://github.com/oilshell/oil/commit/c3eee5fd3b091fff21a58bc821b3c75c499588e5))
- [x] [Zulip](https://oilshell.zulipchat.com/#narrow/stream/121540-oil-discuss/topic/option.20-i.20.20in.20declare.20-i.20v.3D1.2B2.2B3.2B4.20is.20silently.20ignored) 51. BUG option -i in declare -i v=1+2+3+4 is silently ignored

## NYI

- [x] `read -t 0` (Or `select`/`poll`-like feature)
  - what C function do we want to wrap?  `select()` on the terminal?
- [x] [#146](https://github.com/oilshell/oil/issues/146) NYI: `mapfile` / `readarray` ★ (tests [#666](https://github.com/oilshell/oil/issues/666))
- [x] [#701](https://github.com/oilshell/oil/issues/701#issuecomment-1548754086) 44. NYI nocasematch (Fix [#1718](https://github.com/oilshell/oil/pull/1748))

</details>

<details>
<summary>0.8.pre5</summary>

### Bugs Found by Running Ble.sh
- [x] [#653](https://github.com/oilshell/oil/issues/653#issuecomment-611830373) 30. BUG: `${arr[@]::0}` prints all the elements
- [x] [#653](https://github.com/oilshell/oil/issues/653#issuecomment-611830373) 33. BUG: Redirection of 2 is persistent after `: 2>/dev/null >&30` (Fix [#723](https://github.com/oilshell/oil/pull/723))
- [x] [#653](https://github.com/oilshell/oil/issues/653#issuecomment-611830373) 37. BUG: `{fd}>&-` does not close the fd (Fix [#723](https://github.com/oilshell/oil/pull/723))
- [x] [#724](https://github.com/oilshell/oil/pull/724) BUG: Digits in `$((base#num))` are reversed
- [x] [#726](https://github.com/oilshell/oil/pull/726) BUG: `${#BASH_SOURCE}` and `${BASH_SOURCE:offset:length}` count array elements.
- [x] [#729](https://github.com/oilshell/oil/pull/729) BUG: Result of `IFS= read -n 1 char` disappears
- [x] [#731](https://github.com/oilshell/oil/pull/731) BUG: `declare -a arr` removes existing arrays

### Features Needed to Run Ble.sh

- [x] [#653](https://github.com/oilshell/oil/issues/653#issuecomment-611830373) 26. NYI: Dynamic `unset` ([#706](https://github.com/oilshell/oil/issues/706) Tests [#718](https://github.com/oilshell/oil/pull/723)) ★
- [x] [#653](https://github.com/oilshell/oil/issues/653#issuecomment-611830373) 31. COMPAT: shopt for `$ARRAY`? ★ (Fix [#728](https://github.com/oilshell/oil/pull/728))
- [x] [#653](https://github.com/oilshell/oil/issues/653#issuecomment-611830373) 34. NYI: `$BASHPID` (or Current subshell PID)
- [x] [#727](https://github.com/oilshell/oil/issues/727) NYI `1?a=1:1` (Ref [#712](https://github.com/oilshell/oil/issues/712))
- [x] [#728](https://github.com/oilshell/oil/pull/728) NYI: shopt for `$ARRAY`? ★ (Additional fix [#733](https://github.com/oilshell/oil/pull/733))
- [x] [#730](https://github.com/oilshell/oil/pull/730) NYI: `printf %d \'` for `NUL`
</details>

<details>
<summary>Before 0.8.pre5</summary>

- [x] [#620](https://github.com/oilshell/oil/issues/620) NYI: `return 2>/dev/null`
- [x] [#637](https://github.com/oilshell/oil/issues/637) CONSISTENCY: `type return`
- [x] [#537](https://github.com/oilshell/oil/issues/537) NYI: `test -k` ([#649](https://github.com/oilshell/oil/issues/649))
- [x] [#640](https://github.com/oilshell/oil/issues/640) NYI: `((${prefix}a=${prefix}b))` (cf [#644](https://github.com/oilshell/oil/issues/644) [#670](https://github.com/oilshell/oil/issues/670)) ★★
- [x] [#651](https://github.com/oilshell/oil/issues/651) NYI: `unset -v 'a[0]'` ★★
- [x] [#653](https://github.com/oilshell/oil/issues/653#issuecomment-599087679) 1. CONSISTENCY: default `[[ -o emacs ]]` in interactive sessions ★
  - [ ] <del>[#659](https://github.com/oilshell/oil/issues/659) `set +o emacs`</del>
- [x] [#653](https://github.com/oilshell/oil/issues/653#issuecomment-599087679) 2. NYI: `$FUNCNAME` / `$BASH_LINENO` ([#656](https://github.com/oilshell/oil/issues/656))
- [x] [#653](https://github.com/oilshell/oil/issues/653#issuecomment-599087679) 3. BUG: `${*:offset}` ([#658](https://github.com/oilshell/oil/issues/658))
- [x] [#653](https://github.com/oilshell/oil/issues/653#issuecomment-599087679) 4. BUG: `${!prefix@}` self-rewrites ([#657](https://github.com/oilshell/oil/issues/657))
- [x] [#653](https://github.com/oilshell/oil/issues/653#issuecomment-599177874) 5. CONSISTENCY: `declare -A dict=()` ([#661](https://github.com/oilshell/oil/issues/661)) ★★
- [x] [#653](https://github.com/oilshell/oil/issues/653#issuecomment-599177874) 6. NYI: `exec 5<> a.pipe` (cf [#223](https://github.com/oilshell/oil/issues/223) [#667](https://github.com/oilshell/oil/issues/667) [#672](https://github.com/oilshell/oil/issues/672))
- [x] [#653](https://github.com/oilshell/oil/issues/653#issuecomment-599177874) 7. NYI: `exec {fd}> a.txt` (cf [#223](https://github.com/oilshell/oil/issues/223) [#672](https://github.com/oilshell/oil/issues/672))
- [x] [#653](https://github.com/oilshell/oil/issues/653#issuecomment-599177874) 8. NYI: `exec 5>&-` (cf [#223](https://github.com/oilshell/oil/issues/223) [#667](https://github.com/oilshell/oil/issues/667) [#672](https://github.com/oilshell/oil/issues/672))
- [x] [#653](https://github.com/oilshell/oil/issues/653#issuecomment-599177874) 9. NYI: `read -d ''` ([#356](https://github.com/oilshell/oil/issues/356) [#665](https://github.com/oilshell/oil/issues/665)) ★
- [x] [#653](https://github.com/oilshell/oil/issues/653#issuecomment-599177874) 10. ERRMSG: `builtin read`
- [x] [#653](https://github.com/oilshell/oil/issues/653#issuecomment-599177874) 11. NYI: `trap -- ...` / `eval -- ...` ([#662](https://github.com/oilshell/oil/issues/662)) ★★
- [x] [#653](https://github.com/oilshell/oil/issues/653#issuecomment-599177874) 12. NYI: `printf '%()T'` (cf [#650](https://github.com/oilshell/oil/issues/650) [#668](https://github.com/oilshell/oil/issues/668))
- [x] [#653](https://github.com/oilshell/oil/issues/653#issuecomment-599177874) 13. BUG: `${var=x}`
- [x] [#653](https://github.com/oilshell/oil/issues/653#issuecomment-599177874) 14. DOC: Bash/Oil diff
  - [x] [#648](https://github.com/oilshell/oil/issues/648) recursive arithmetic evaluation ☆ (tests [#686](https://github.com/oilshell/oil/issues/686))
  - [x] [#664](https://github.com/oilshell/oil/issues/664) ERRMSG: error inside `$((a))`
- [x] [#653](https://github.com/oilshell/oil/issues/653#issuecomment-599222774) 15. NEWFEAT: `OIL_VERSION` / `OIL_VERSINFO`? [#683](https://github.com/oilshell/oil/issues/683)
- [x] [#653](https://github.com/oilshell/oil/issues/653#issuecomment-599222774) 17. BUG: `${arr[0]=x}` ([#660](https://github.com/oilshell/oil/issues/660)) ★
- [x] [#653](https://github.com/oilshell/oil/issues/653#issuecomment-609458027) 18. BUG? An empty variable in recursive arithmetic evaluation produces fatal error (e379b61)
- [x] [#653](https://github.com/oilshell/oil/issues/653#issuecomment-609458027) 20. BUG `${!prefix@}` fails when prefix matches with an array name (daab1d6)
- [x] [#653](https://github.com/oilshell/oil/issues/653#issuecomment-609458027) 21. BUG `${x/^}` crashes (dbf9e00)
- [x] [#653](https://github.com/oilshell/oil/issues/653#issuecomment-609516596) 23. BUG: `declare -F` funcname doesn't accept non-alphanumeric characters in funcname ★★ (ec62c8a)
- [x] [#653](https://github.com/oilshell/oil/issues/653#issuecomment-609516596) 25. NYI: Attributes `${var@a}` ([#689](https://github.com/oilshell/oil/issues/689))
- [x] [#653](https://github.com/oilshell/oil/issues/653#issuecomment-611830373) 27. NYI: flags `rx` in `${var@a}` (14548dc)
- [x] [#653](https://github.com/oilshell/oil/issues/653#issuecomment-611830373) 36. BUG: `read` fails on empty lines ([#705](https://github.com/oilshell/oil/issues/705)) ★★

</details>

# Try out ble.sh with OSH

Currently, ble.sh does not fully work on Oil. Only a part can be run for testing purpose.

## Clone ble.osh

```bash
$ git clone --recursive http://github.com/akinomyoga/ble.sh -b osh ble.osh
$ cd ble.osh
$ make
```

## Update ble.osh

The branch `osh` is occasionally force-pushed so need to be forcibly updated by `git reset --hard` or `git checkout -B`. **Please be careful not to have your own commits in `osh` branch or edits in the working tree before running the following commands. They will be lost. You need to save your changes in another branch.**

```bash
$ cd ble.osh
$ git fetch origin
$ git checkout -B osh origin/osh
$ make
```

## Try unit tests for `ble/util`

```bash
$ cd ble.osh
$ osh --rcfile oshrc.test-util
```

## Try `read -e` by `ble.sh`

The builtin `read -e` (read with line editor) is emulated by `ble.sh`. Minimal initialization for testing `read -e` is available with `oshrc.read` in `osh` branch of `ble.sh`.

```bash
$ cd ble.osh
$ osh --rcfile oshrc.read
$ read -e
```

Specify prompt (`-p`) and initial contents (`-i`):
```bash
$ read -e -p '[\u@\h \W]\$ ' -i 'echo hello'
```


Related: [[Running Package Builds with OSH]]

