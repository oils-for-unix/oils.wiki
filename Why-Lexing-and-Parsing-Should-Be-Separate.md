- General **principle**: Lexing and parsing are fundamentally different.  There's no hard line between lexing and parsing for a given language, or across languages, but I follow these guidelines:
  * A lexer recognizes the **non-recursive** structure of a language. Its output is a **token stream**.
  * A parser recognizes the **recursive** structure of a language. Its output is a **tree**.
- **Performance**, i.e. do the easy thing (lexing) with the **fast** algorithm, and the hard thing (parsing) with the **slow** algorithm.
  - Lexing with regexes is nice because it can be done in `O(n)` time and `O(1)` space (using automata-based techniques).
    - There is essentially **one algorithm** for lexing -- march forward through the input exactly once.
  - Parsing CFGs is `O(n^3)` in general, and parsing PEGs either takes `O(n)` space (packrat parsing) or exponential time (backtracking)
    - There are **many algorithms** for parsing, each with a complex set of tradeoffs.  Also see [[Parsing Models Cheatsheet]].
  - **Important point**: separating lexing and parsing **reduces the n** in your `O(n^3)`. 
- **Ease of Development / Debugging** -- In my experience

Threads/comments:

- https://www.reddit.com/r/ProgrammingLanguages/comments/a80stl/are_there_any_languages_that_use_a_peg_in_their/ec9lvko/
- https://www.reddit.com/r/ProgrammingLanguages/comments/9plvqa/question_about_language_creation_tools/e82yvvy/?context=8&depth=9

