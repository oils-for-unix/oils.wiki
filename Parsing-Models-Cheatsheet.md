(Back to [[Shell Autocompletion]])

From Zulip:

Here is my cheatsheat for power vs. complexity:

- Basic regexes (e.g. BRE grep/sed or ERE with awk, egrep): linear time matching, constant space
- Perl style regexes (now in Python, Ruby, JS, etc.): exponential in the worst case.  (Russ Cox's articles are all about this.)
- Arbitrary CFG: `O(n^3)`.   There are like 10 different algorithms to recognize CFGs, with complex sets of advantages and disadvantages.
  - LR grammar (yacc): `O(n)`, accepting all the limitations with shift-reduce conflicts and such
  - LL grammar
    - Python's pgen: LL(1) which can be matched in O(n) time.
    - ANTLR: started out as LL(k) which I believe is also O(n), but ANTLR v4 introduce a more poweful model.
- PEG: exponential backtracking or linear time memoized packrat parsing.
- Turing complete code: you can write arbitrarily slow code, but people generally don't, because it's **obvious** when you have an `O(n^2)` loop or are doing exponential backtracking.


