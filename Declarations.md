Declarations are statements that introduce new code elements to be reused in other parts of the code, such as variables, functions, or members of types.

## Variables

Variable declarations define named slots to store values into, to be identified later by their name. They are introduced by a keyword such as `let` or `var` that specifies their semantics.

### Syntax
```antlr
variable_declaration:
  ('let' | 'var' | 'use' 'var'? | 'const')
    pattern '=' expression
    (',' pattern '=' expression)*;
```

Each variable declaration consists of at least one *binding* that matches the result of the evaluated expression to the [pattern](Patterns) (must be total). The most common kind of pattern used for variables is the variable pattern, which consists of a single name with a lower-case first character, optionally followed by a type assertion via `as`:
```fsharp
// `let` declaration binding the value 1 to the variable `a`:
let a = 1

// Same but with an explicit type assertion:
let a as int = 1
```

It is also possible to bind multiple variables from a single binding by using a pattern with multiple variables, or other more complex patterns:
```vb
// Deconstructing a tuple:
let (x, y, z) = (1, 2, 3)

// Deconstructing color components via a custom pattern:
case function Color(c as Color)
  return (c.R, c.G, c.B, c.A)
end
let Color(r, g, b, a) = Color.Red
```

Depending on the keyword used to declare the variables, their semantics differ:
* `let` defines variables that are immutable, i.e. their values cannot be changed by reassignment.
* `var` defines mutable variables, whose value can be changed later via `=`.
* `use` defines variables of types that implement `System.IDisposable`, supporting deterministic cleanup. When such variables go out of scope, `Dispose` is automatically called on their values. When `use var` is used, the variables are mutable.
* `const` defines compile-time constants, which may be used in places where compile-time constant expressions are required (such as attributes).

The same variable may be re-defined multiple times, unless the definition would result in a package or type member with the same name. Normally, the names of the newly bound variables are not visible in the expressions that initialize them, however this can be changed using `#pragma recursive`:
```rust
// Error because `r2` is used before its definition:
let
  r1 = { Other = r2 },
  r2 = { Other = r1 }

// Fine now, creates two records pointing to each other:
#pragma push recursive on
let
  r1 = { Other = r2 },
  r2 = { Other = r1 }
#pragma pop recursive
```

## Functions

Functions are named blocks of code that may be executed multiple times when the function is called, optionally with variable parameters initialized by the values of the arguments passed alongside the call.

### Syntax
```antlr
function_declaration:
  'inline'? 'function' identifier '?' ('(' (pattern ((',' | ';') pattern)*)? ')')+
    ('as' type ';'?)?
    statement*
  'end';
```

The function declaration is indicated by the `function` keyword, preceded by optional modifiers, and followed by the name of the function and its parameters, each expressed by a total [pattern](Patterns).

#### Parameters

Due to the way the underlying F# runtime exposes functions, there are two styles of function parameters/arguments:

* Tupled parameters are separated by `,` and generally indicate tightly aggregated values, components of a whole, or values with positional meaning. They are often materialized as [class tuples](Built‐in-types#tuples), meaning they can be passed as a single value, or constructed using the [spread operator `..`](Symbols-and-operators#pseudo-operators). The individual parameters separated by `,` may never be empty.
* Curried parameters are separated by `;` or enclosed in parentheses, and generally express different roles or entities the function puts into relation. As their name suggests, they perform automatic currying when called ‒ only the first few arguments may be provided, resulting in a new function with the rest of the parameters. The individual parameters separated by `;` may be empty, indicating an unused `unit` parameter.

Both styles of parameters may be employed for a single function, useful when there are multiple parts of the parameters that benefit from both of them. In either case, the style of arguments when the function is called must match its declaration's style of parameters.

```fs
// Coordinates are sensible to be expressed as a tuple:
function createPoint(x, y, z)
  ...
end

// Needs to be called the same way:
createPoint(1, 2, 3)
// But also works when a class tuple is passed:
let coords = (as class; 1, 2, 3)
createPoint(coords)
// In the case of any tuple, `..` can be used:
let coords = (1, 2, 3)
createPoint(..coords)

// Two endpoints of a relation are sensible to be expressed as curried:
function drawLine(point1; point2)
  ...
end

// Also called the same way:
drawLine(p1; p2)

// Can specify the first argument and leave the rest for later:
let drawTo = drawLine(p1)
drawTo(p2)
drawTo(p3)
```

#### When to use tupled and curried parameters

When unsure about which style to use for new functions, it is reasonable to default to the tupled style, because it matches the form in which native .NET methods are always exposed. When writing imperative or mostly imperative code, there are not that many situations that would benefit from automatic currying, since that operation can also be expressed manually: `let createPoint2D = createPoint & 0` fills the first parameter and produces a new function taking two (tupled) parameters.

There are no performance differences between the two styles of parameters when the function is called normally. However, there are other caveats associated with both styles:

* As mentioned, the tupled form may also be satisfied with a single value that is deduced to be a tuple. This may be unintended

When using the curried form, it is recommended to use `;` when the parameters are meant to be used together, and individual `(`…`)` packs when separately:

```fs
// Expected to be called as drawLine(a; b):
function drawLine(point1; point2)
  ...
end

// Exactly the same but suggests using `drawLine(a)`:
function drawLine(point1)(point2)
  ...
end
```

### `inline` functions and recursion

The `inline` modifier may be used in a function declaration to indicate that the function should be inlined at the call site. This has significant effects on the nature of the function:

* The function's body is inserted into every location where it is called, which gives the compiler more opportunities at optimization. As a result, it may be able to reason better about the flow of code and elide certain constructions.
* As a result, all code elements referenced from within the function must also be visible to any potential caller.
* Certain additional operations become available in the function's body, such as using operators on generic types, or invoking constrained members.
* Depending on the number of utilized operations of this kind, the function may not be usable from other .NET languages, or may resort to reflection to work there or when called dynamically (offering worse performance as a result).

The `inline` modifier also affects how a function is able to reference itself and other functions. By default, a function may reference itself and even any of the _following_ functions, as long as they are not separated by other statements. This behaviour is broken when any of those functions is declared `inline`:
```fs
// This works:
function f1()
  f2()
end

function f2()
  f3()
end

function f3()
  ...
end

function f()
  f()
end

// This does not:
inline function f1()
  f2()
end

inline function f2()
  ...
end

inline function f()
  f()
end
```