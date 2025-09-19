Patterns are expression-like constructs that are used to test whether a value has a particular shape, and, optionally, extract any relevant variable parts. They are used in all constructs that store values in variables, such as `let`/`var` statements, `function` parameters, primary constructors, and `case` rules.

Patterns may be considered "partial" or "total". A total pattern always succeeds and thus is useful only for extracting variables from structured values, while a partial pattern may reject certain inputs. Partial patterns are allowed only in `case` rules, since in the case of an unsuccessful match, the control flow proceeds to the next `case` or `else`.

The syntax of patterns parallels that of expressions, using the same constructs and operators, "undoing" the expression that would form the matched value, into its individual components.

## Constant patterns

Any numerical constant, literal string, or other built-in value in itself forms a pattern, testing whether the matched value equals to that constant. In addition, a qualified or unqualified name may also be used to test against a named constant or `enum` member.

## Named patterns

Named patterns mimic function calls, referring to a pre-existing discriminator, either a union case or a case function, to match the value and extract its components.

## Logic patterns

Patterns may form logical conjunctions or disjunctions using `and` and `or`. Similarly to [expressions](Symbols-and-operators#logical), both operators are mutually nonassociative, requiring parentheses to indicate precedence.

* Patterns separated by `or` indicate multiple unrelated alternative shapes of the value. They can differ in structure, but all alternatives must export the exact same set of variables.
* Patterns separated by `and` indicate progressive refinement of the value. Unless grouped in parentheses, the type of the preceding patterns in conjunction restricts the type of the following patterns; for example `is<int> and NonZero()` references the `NonZero` named pattern expecting `int`.

## Type-testing patterns

A pattern preceded by `is` permits optional `narrow` operation to transform the type of the input to the type of the output (i.e. the argument to `is`). The type is generally inferred from context, but may be indicated using `<`…`>`, such as `is<int> i`.
