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

Each variable declaration consists of at least one *binding* that matches the result of the evaluated expression to the [pattern](patterns). The most common kind of pattern used for variables is the variable pattern, which consists of a single name with a lower-case first character, optionally followed by a type assertion via `as`:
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

Functions are named blocks of code that may be executed multiple times when the functions are called, optionally with variable parameters initialized by the values of the arguments passed in the call.

### Syntax
```antlr
'inline'? 'function' identifier '?' ('(' (pattern ((',' | ';') pattern)*)? ')')+
  ('as' type ';'?)?
  statement*
'end'
```