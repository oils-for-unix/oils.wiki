- **Code Clarity**: Lexing and parsing are fundamentally different.  There's no hard line between lexing and parsing (for a given language, or across languages), but here is a clear way to organize it, which will help people modifying the code:
  * A lexer recognizes the **non-recursive** structure of a language. Its output is a **token stream**.
  * A parser recognizes the **recursive** structure of a language. Its output is a **tree**.
- **Performance**, i.e. do the easy thing (lexing) with the **fast** algorithm, and the hard thing (parsing) with the **slow** algorithm.
  - Lexing with regexes is nice because it can be done in `O(n)` time and `O(1)` space (using automata-based techniques).
    - There is essentially **one algorithm** for lexing -- march forward through the input exactly once.
  - Parsing CFGs is `O(n^3)` in general, and parsing PEGs either takes `O(n)` space (packrat parsing) or exponential time (backtracking)
    - There are **many algorithms** for parsing, each with a complex set of tradeoffs.  Also see [[Parsing Models Cheatsheet]].
  - Important point: separating lexing and parsing **reduces the n** in your `O(n^3)`.  In any real program, there are many more characters than tokens.
- **Code stability** / architecture.  Lexing is straightforward and "solved", but parsing isn't.  Roughly speaking, there's one algorithm to lex any language, but there are many possible choices for parsing technology.  The best parsing model isn't clear up front.  It depends on the details of the language.  (If you're parsing an existing language, I would recommend using the same parsing model that the original parser used.)
- **Ease of Development / Debugging** -- In my experience, it is hard to debug PEGs for large grammars, because lexing and parsing are intermingled.  The gibes with comments here and below:
  - https://www.reddit.com/r/ProgrammingLanguages/comments/9plvqa/question_about_language_creation_tools/e82wqb4/

> I used to use a PEG for my language, but I had to move away because the error messages were so bad I couldn't iterate on the parser because I couldn't understand what was going wrong.

Threads/comments:

- https://www.reddit.com/r/ProgrammingLanguages/comments/a80stl/are_there_any_languages_that_use_a_peg_in_their/ec9lvko/
- https://www.reddit.com/r/ProgrammingLanguages/comments/9plvqa/question_about_language_creation_tools/e82yvvy/?context=8&depth=9

Not a strawman:

https://fosdem.org/2019/schedule/event/perl6newtool/ - *The great part is that you no longer need to split your language implementation in traditional phases: lexer, parser, etc.* -- IMO this is a mistake, at least for medium/large languages.

