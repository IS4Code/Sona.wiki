There are several decisions made during the shaping of the language that merit further elaboration. This page serves as an overview of those decisions, together with explanation.

## Keywords or special symbols?
_Problem_: In which locations should keywords be used, as opposed to special characters or operator-like constructs?

_Decision_: Lua-like style of keywords vs. operators shall be retained (and extended), maintaining the same underlying principles, i.e. to use keywords in control structures, to delimit different parts of the program, or to indicate special behaviour, as opposed to symbols used for operations and being limited to expressions.

_Rationale_: In a lightweight scripting language, code needs to be self-explanatory to be well-understood by beginners, who often learn by examples and discover the language as they go. When a piece of code serves as a starting point to discover a feature not found in languages people are familiar with, such a feature should be clearly identified in code to be looked up by, and in that case, a keyword is the better option. Compare with F# having over 10 kinds of "parentheses", mostly without any hints to give off their meaning (`(|…|)`, `[|…|]`, `{|…|}`...), and in some situations with different meaning depending on context (e.g. both computation expressions and record expressions use `{…}`).

## Comments
_Problem_: What style of comments should be used? Lua uses a style of comments not found in common programming languages, with a bit unwieldy but consistent syntax of `--[[` (or `--[=[`, `--[==[` and so on) for block comments. This combines line comments with the long brackets used for strings, having the benefit of supporting nested comments this way. This is something F# also supports, but in a different way ‒ block comments in F# (`(*…*)`) recognize a limited number of normal tokens, including strings and other block comments.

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

## Collection construction
_Problem_: What syntax should be reserved to the construction of lists, arrays, or arbitrary sequences?

_Decision_: Distinct syntax shall be used only for the two basic .NET types ‒ arrays (`[…]`) and enumerables (`{…}`, resembling that of records). `{}` shall denote an empty sequence.

_Rationale_: The list is the go-to collection type in F#, used for aggregating values of arbitrary count. However, it does not interact well with the .NET ecosystem as a whole, and is less performant than arrays. For the sake of simplicity, list should be relegated to a second-class citizen, freeing up the `[…]` syntax to be used for arrays, which benefit from optimized construction more than list does. `List.ofSeq{…}` is made possible thanks to the elision of parentheses in simple function calls, leading to a readable (and still optimized in case of `List.ofSeq`) syntax even for custom collection types.

## Computation expressions
_Problem_: How should F# computation expressions be exposed, in a way that is convenient yet general enough to be usable for `async`, `task`, `query`, `option`, and other commonly used workflows?

### Bind
_Problem_: How to expose the monadic "bind" operation, which is denoted using `!` in F# and represents a transition from a wrapped type to the unwrapped type?

_Decision_: The operation shall be denoted using the `follow` keyword, acting as a pseudo-operator on the expression used in statements that allow it. For example, `let a = follow b` translates to `let! a = b` in F#. A single `follow` statement translates to `do!`.

_Rationale_: In line with the principles of the language, this operation needs to be indicated by a keyword, to be easily recognizable and searchable. While such a keyword could modify the statement itself, using it alongside the expression makes it clear that it has a different type than the corresponding storage location, easily explainable to people coming from languages with `await` as a generalized version thereof, and potentially usable even in sub-expressions in case F# starts supporting it.  
The keyword should be chosen in a way that best depicts the operation, and is reasonably accurate. While other languages have operations like `await` or `unwrap`, these put too much focus on only one aspect of the underlying operation. `follow` has the benefit of being semantically close to `await` but in a spatial dimension rather than temporal, while hinting at the continuation passing that happens under the hood.

### Blocks and expressions
_Problem_: F# only has computation _expressions_ because F# does not have statements. In a language with statements and blocks, how should a computation be expressed in a way that is convenient and applicable in all situations?

_Decision_: A computation shall be entered using the `with` statement, taking an expression that evaluates to the computation builder. All statements that follow the `with` statement in the same block are executed as a part of the computation. The statement itself (including its trailing statements) is _returning_ (meaning it produces a definite value that is used as a result of the current function), but with measures that prevent mistakes: the trailing statements must be terminating or returning (thus there is no open path), or the `with` statement itself must not be a part of a conditionally returning statement (thus it ends with the end of the function). These restrictions can be lifted by using `follow with` instead, which has the same syntactic category as its trailing statements (thus it allows even `break` and `continue`), however, the code ensures that the computation block's effects are observed (by translating to `do!` in an outer computation, and by ensuring it returns the unwrapped type outside a computation).

_Rationale_: The syntax needs to be sufficiently versatile, yet not too verbose, to be usable in the two primary locations: functions and `inline do`. Unlike in C#, `async` is not a keyword in F#, and the syntax has to reflect this fact by supporting any expression. This can be achieved easily for `inline do`, yet functions do not offer that many opportunities for optional expressions. For this reason, the placement of the syntax is better to follow closely the order in F# (e.g. `let f(): Async<_> = async {`), correctly placing the workflow _last_ in the function "definition" as it is merely an implementation detail (additionally, it could depend on the parameters). With the placement of the syntax identical to the position of the first statement, making it an actual statement solves all the previous issues, and works at the start of all blocks (including `inline do`).  
The actual keyword is chosen to express a change in context akin to the `with` statement found in other languages which brings an object's members into scope. This is aimed at custom operations that could be used for a similar purpose, and despite colliding with `with` in expressions, such an issue is unlikely to come up in practice (the expression version of `with` is preferred over the statement when applicable, but that cannot occur at a beginning of a block, and even in other locations, expression `with` needs `{…}` to specify the members). Lastly, `with …` is preferable over `with … do` (unlike F#) to avoid the awkward situation of always having to write `end end` in the majority of functions using it (and the same intent can still be expressed using `do with …`).
