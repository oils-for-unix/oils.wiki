- **Performance**
- **Ease of Development / Debugging**
- General principle: Lexing and parsing are fundamentally different.  There's no hard line between lexing and parsing for a given language, or across languages, but I follow these guidelines:
  * A lexer recognizes the **non-recursive** structure of a language. Its output is a **token stream**.
  * A parser recognizes the **recursive** structure of a language. Its output is a **tree**.

Threads/comments:

- https://www.reddit.com/r/ProgrammingLanguages/comments/a80stl/are_there_any_languages_that_use_a_peg_in_their/ec9lvko/
- https://www.reddit.com/r/ProgrammingLanguages/comments/9plvqa/question_about_language_creation_tools/e82yvvy/?context=8&depth=9


