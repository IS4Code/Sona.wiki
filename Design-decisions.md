There are several decisions made during the shaping of the language that merit further elaboration. This page serves as an overview of those decisions, together with explanation and discussion.

## Keywords or special symbols?
_Problem: Where should keywords be used as opposed to special characters or operator-like constructs?_

In Lua, keywords are used pretty consistently in control structures, to delimit different parts of the program, or to indicate special behaviour, as opposed to symbols which are used for operations and are pretty much always limited to expressions.

In a lightweight scripting language, code needs to be self-explanatory to be well-understood by beginners, who often learn by examples and discover the language as they go. When a piece of code serves as a starting point to discover a feature not found in languages people are familiar with, such a feature should be clearly identified in code to be looked up by, and in that case, a keyword is the better option. Compare with F# having over 10 kinds of "parentheses", mostly without any hints to give off their meaning (`(|…|)`, `[|…|]`, `{|…|}`...), and in some situations with different meaning depending on context (e.g. both computation expressions and record expressions use `{…}`).

For this reason, Lua-like syntax shall be retained (and extended), maintaining the same underlying principles.

## Comments
_Problem: What style of comments should be used?_

Lua uses a style of comments not found in common programming languages, with a bit unwieldy but consistent syntax of `--[[` (or `--[=[`, `--[==[` and so on) for block comments. This combines line comments with the long brackets used for strings, having the benefit of supporting nested comments this way. This is something F# also supports, but in a different way ‒ block comments in F# (`(*…*)`) recognize a limited number of normal tokens within block comments (including strings and other block comments).

While both features sound useful in theory, they are not that commonly utilized, and also have some disadvantages ‒ block comments in Lua require special parsing rules not expressible in some grammar languages, while F# comments in a sense must contain valid F# code, making them cumbersome for use in other situations. Therefore, *neither* of those styles shall be used, borrowing the `//` and `/*…*/` syntax found in C# and other C-like languages.

## Newlines in strings
_Problem: What does a newline in a normal string mean?_

In the traditional view, text files consist of a sequence of lines, each terminated by a newline character. This makes strings problematic, as despite being usually regarded as a single token, they might be split between multiple lines, if they contain a newline character. In contrast, modern parsers usually do not read input files line by line, and recognize the newline character as special only for the purpose of diagnostics. Many languages, however, still disallow normal strings to continue past a newline.

In F#, both normal and verbatim strings may freely contain any newline characters with no special handling. There is however another option ‒ to ascribe different meaning to both kinds of strings in a way that is consistent with their purpose.

Verbatim strings shall interpret newline characters (`\r` and `\n`) literally, as any normal string character, like in F# and C#. In normal strings, however, a newline sequence shall be interpreted as a line terminator in the *compiler*'s environment, using whichever character sequence [`Environment.NewLine`](https://learn.microsoft.com/cs-cz/dotnet/api/system.environment.newline) reports. This is beneficial, as due to the interpreted nature of the language, the compiler's environment is usually the same as the target environment, and thus normalizing the line endings improves consistency of behaviour of code coming from sources with improper normalization.

## Syntax of types
_Problem: What syntax to pick to express compound types?_

In F#, the types of expressions are usually written in a very different way from the expressions that produce them. For example, `fun (x, y) z -> ()` creates a value of type `_ * _ -> _ -> unit`.

To keep the syntax clearer, the types of functions, tuples, and similar shall be denoted in a way that matches the corresponding expressions, for example the type of `(0, 1)` is `(int, int)`, the type of `function(x: int): int` is `function(int): int`, and so on.