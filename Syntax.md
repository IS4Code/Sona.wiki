The syntax is governed by several basic principles, inspired in majority by Lua:
#### Small vocabulary and keyword preference
The collection of keywords and operators is kept small, to make all programs recognizable and not burdened with niche special syntax. Instead, the recognized tokens may be placed together to form compounds, like `inline function`, or may have different meanings depending on context. Like in Lua, control statements prefer keywords over parentheses, and all blocks are terminated by `end`; there is no short syntax to use a single statement instead of a block.

The lack of explicitness in operators sometimes needs to be balanced by explicit type declarations, for example the operator `..` is used to concatenate both strings and sequences, but also to form ranges of numbers, so in contexts where multiple options are applicable, the type must be given explicitly to force to correct interpretation.
#### Whitespace is irrelevant
Aside from a few exceptions, the syntax does not distinguish between whitespace or depend on it for purposes other than separating tokens. It is very well possible to write a program or parts of it in a single line, without affecting any of the semantics.

The exceptions where whitespace is significant are:
* Normal strings may not cross a newline in the source file. The newline must be expressed as `\r\n` or `\n`, `Environment.NewLine`, or verbatim strings must be used. Note that all of these options yield different results ‒ `\r\n`/`\n` force a particular line ending sequence (Windows/network or Linux), `Environment.NewLine` uses the target environment's sequence, while verbatim strings use the exact sequence used in the file, usually one used by the platform where it was produced.
* Directives operate in a mode where *all* whitespace is significant ‒ newline is used to end the directive, while other whitespace (spaces, tabs, or form feed) is used to separate arguments within a directive. This may be avoided by using parentheses, which switch to the normal parsing mode ‒ for example, `#item attr 1 +2` is interpreted as having 2 parameters, while `#item attr (1 +2)` does not treat the space as a separator.
* Line comments (`//`) terminate at the end of the line. The newline itself is not a part of the comment.
#### Semicolons are optional
Each statement may be terminated by exactly one semicolon, but there is generally no need for that unless in very specific scenarios:
* Like in Lua, there is a situation where parentheses could be interpreted as a function call:
  ```lua
  f()
  (x).g()
  ```
  Here, `f()(x)` is the preferred interpretation per the language rules, treating the result of calling `f` as a function. This situation does not pose as big of a risk as in Lua, since F# prohibits a type-unsafe call, but to prevent the syntax from being interpreted this way, `;` must be used.
* The semicolon is also meaningful when multiple functions are declared in one place:
  ```lua
  function f()
    g()
  end
  function g()
    h()
  end
  function h()
    f()
  end
  ```
  This group is treated as a single statement, declaring all functions at once and thus allowing one to refer to functions below it. Placing `;` between the functions separates them from each other, making the later-defined functions no longer callable from earlier-defined ones.