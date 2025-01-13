There are several decisions made during the shaping of the language that merit further elaboration. This page serves as an overview of those decisions, together with explanation.

## Keywords or special symbols?
_Problem_: In which locations should keywords be used, as opposed to special characters or operator-like constructs?

_Decision_: Lua-like style of keywords vs. operators shall be retained (and extended), maintaining the same underlying principles, i.e. to use keywords in control structures, to delimit different parts of the program, or to indicate special behaviour, as opposed to symbols used for operations and being limited to expressions.

_Rationale_: In a lightweight scripting language, code needs to be self-explanatory to be well-understood by beginners, who often learn by examples and discover the language as they go. When a piece of code serves as a starting point to discover a feature not found in languages people are familiar with, such a feature should be clearly identified in code to be looked up by, and in that case, a keyword is the better option. Compare with F# having over 10 kinds of "parentheses", mostly without any hints to give off their meaning (`(|…|)`, `[|…|]`, `{|…|}`...), and in some situations with different meaning depending on context (e.g. both computation expressions and record expressions use `{…}`).

## Comments
_Problem_: What style of comments should be used? Lua uses a style of comments not found in common programming languages, with a bit unwieldy but consistent syntax of `--[[` (or `--[=[`, `--[==[` and so on) for block comments. This combines line comments with the long brackets used for strings, having the benefit of supporting nested comments this way. This is something F# also supports, but in a different way ‒ block comments in F# (`(*…*)`) recognize a limited number of normal tokens within block comments (including strings and other block comments).

_Decision_: The `//` and `/*…*/` syntax found in C# and other C-like languages is borrowed.

_Rationale_: While both features sound useful in theory, they are not that commonly utilized, and also have some disadvantages ‒ block comments in Lua require special parsing rules not expressible in some grammar languages, while F# comments in a sense must contain valid F# code, making them cumbersome for use in other situations.

## Newlines in strings
_Problem_: What does a newline in a normal string mean? In F#, both normal and verbatim strings may freely contain any newline characters with no special handling, while Lua prohibits an end-of-line sequence in normal strings, and normalizes them to `\n` in bracketed strings.

_Decision_: Verbatim strings shall interpret newline characters (`\r` and `\n`) literally, as any normal string character, like in F# and C#. In normal strings, however, a newline sequence shall be interpreted as a line terminator in the *compiler*'s environment, using whichever character sequence [`Environment.NewLine`](https://learn.microsoft.com/cs-cz/dotnet/api/system.environment.newline) reports.

_Rationale_: In the traditional view, text files consist of a sequence of lines, each terminated by a newline character, which is arguably one of the reasons multi-line strings are commonly rejected, as parsers would need to split a single token between multiple lines. Modern parsers, however, do not read input files by lines, but by characters. When there are two styles of strings already, as is common in .NET languages, it is beneficial to ascribe different meaning to both kinds of strings in a way that is consistent with their purpose. Due to the interpreted nature of the language, the compiler's environment is usually the same as the target environment, and thus normalizing the line endings improves consistency of behaviour of code coming from sources with improper normalization.

## Syntax of types
_Problem_: What syntax to pick to express compound types? In F#, the types of expressions are usually written in a very different way from the expressions that produce them. For example, `fun (x, y) z -> ()` creates a value of type `_ * _ -> _ -> unit`.

_Decision:_ To keep the syntax clearer, the types of functions, tuples, and similar shall be denoted in a way that matches the corresponding expressions, for example the type of `(0, 1)` is `(int, int)`, the type of `function(x: int): int` is `function(int): int`, and so on.

## Currying or tuples for calls
_Problem_: Should function calls correspond to the currying (`f 1 2 3`) or tuple (`f(1, 2, 3)`) form? In F#, the curried form is more commonly used for functions to improve composition, while the tuple form is used for methods.

_Decision_: All of function calls, declarations, expressions, and types shall use the tuple form for `,`-separated arguments, and currying for `;`-separated arguments. The `echo` command shall use the curried form for `,`-separated arguments, and does not allow `;`.

_Rationale_: It is not possible to distinguish a function call from a method call in syntax only, hence the adopted argument form must be consistent for both. Since .NET methods are exposed using the tuple form, adopting it as the default is better. The curried form is already expressible this way, as `f()()()`, but, since `;` is commonly used in programming languages in locations where empty elements are allowed, using it as a syntactic sugar like `f(;;)` is desirable for calling idiomatic F# functions (and is far less surprising than `f(,,)`). The `echo` command is usually implemented using `printf` and similar functions, where tuple arguments are not used.