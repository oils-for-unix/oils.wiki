TODO: Fill this out


Good question, I will write something up and post it here!

It will look something like this:

1. Change the shebang line as you say. This may uncover some problems (e.g. `ble.sh` found arithmetic expression bugs when running under OSH)
   * You can use a bunch of features like var, const, setvar, proc now
1. Add `shopt --set oil:basic` to the top of your program. This may uncover more problems, and it will also unlock even more new features. Probably the biggest change is quoting / simple word eval.


## Related

- [[What Is Expected To Run Under OSH]]

