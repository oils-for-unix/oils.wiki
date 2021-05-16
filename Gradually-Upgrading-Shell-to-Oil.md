The slogan of Oil is that it's **our upgrade path from bash to a better language and runtime*.

How exactly does that work?  This page will give you an idea.  Written in response to [this lobste.rs thread](https://lobste.rs/s/d9xics/bourne_shell_bash_aren_t_right_languages).

## Step 1: Run `osh myscript.sh`

You most likely won't notice any difference, except perhaps better error messages when the script fails.  (If you want gory details, see the [Known Differences doc](https://www.oilshell.org/release/latest/doc/known-differences.html), but again these differences are small and rare.)

Optional: change the shebang line to something like `#!/usr/local/bin/osh`.

### New Features

You can now start using features like `var`, `const`, `setvar`, and `proc`.  You can just write them in the middle of your shell program.

```
const name = 'World'
var x = {greeting: "Hello $name"}  # A Python/JavaScript-like dictionary, with shell strings!

proc mycopy(src, dest) {  # named parameters!
  cp --verbose $src $dest
}
```


## Step 2: Add `shopt --set oil:basic` To the Top of Your Program




TODO: Fill this out


Good question, I will write something up and post it here!

It will look something like this:

1. Change the shebang line as you say. This may uncover some problems (e.g. `ble.sh` found arithmetic expression bugs when running under OSH)
   * You can use a bunch of features like var, const, setvar, proc now
1. Add `shopt --set oil:basic` to the top of your program. This may uncover more problems, and it will also unlock even more new features. Probably the biggest change is quoting / simple word eval.


## Related

- [[What Is Expected To Run Under OSH]]


