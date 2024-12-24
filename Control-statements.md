Control statements alter the flow of code and affect the execution of other statements.


## `if`

### Syntax
```antlr
if_statement:
  'if' expression 'then'
    statements
  ('elseif' expression 'then'
    statements)*
  ('else' statements),
  'end';
```

## Syntactic categories

A control statement can be *syntactically* placed in a specific category based on all execution paths going through the statement, including all the immediate statements following it (the *trailing* statements):
* *Terminating*, if *all* paths contain `throw` or another terminating statement, and do not go through a `try` statement that may catch the exception.
* *Returning*, if *some* paths contain `return` or another returning statement, and all other paths contain a terminating statement.
* *Interruptible*, if *some* paths contain `break` or `continue` or another interruptible statement, unless the path goes through a control statement to which the interruptible statement pertains, and all other paths are open or contain a terminating statement.
* *Conditional*, if *some* paths contain a returning statement and among the other paths at least one is not terminating, or *some* paths contain a conditional statement.
* *Free*, if not in any other category.

The recursive nature of these rules is important to bypass syntactic restrictions on normal statements, for example `throw` and `do throw end` are both considered terminating. The overall distinction is necessary to maintain because F# does not support exiting a block natively, and so all such blocks need to be rewritten in a semantically equivalent form without any unsupported statements:
* Free statements do not affect the flow of code in any way, and do not require any special behaviour.
* The trailing statements of returning and terminating statements are *ignored*. While they are treated during compilation as any other piece of code, they do not participate in any relevant execution paths.
* Terminating statements are regarded as able to produce a value of any type (by virtue of never returning). A function ending with a terminating statement is thus also able to produce a value of any type. They also act as a sort of "wildcard", by acting as returning when necessary.
* Returning statements always produce a single value. A function ending with a returning statement is thus able to get its value from it directly.
* Interruptible statements affect the behaviour of enclosing statements, and require similar handling as returning or conditional statements, but do not have effect outside the control statement they relate to. While it is possible to further differentiate between interrupting and conditionally interrupting statements, the former is generally not useful, and so a single category is used for statements that always end on `break`/`continue` as well as those that have other paths, as control blocks generally need to be modified to provide support for interruption (or returning).

Note that the placement of a statement in one of these categories depends on *syntactical* analysis, not semantic. This means that the mere presence/absence of `return`, `throw` or similar within the relevant parts of the statement is the sole deciding factor, not information that could be derived from types, constants, or similar static analysis.

### Examples
```lua
if c then
  print(x)
end
```
The `if` is a free statement, since there are no special statements that would affect its category.

```lua
if c then
  return x
end
```
This `if` is a conditional statement, since one path through it (when `not c`) does not go through the `return`.

```lua
if c then
  return x
end
return y
```
This `if` is a returning statement. Even though the `if` itself did not change, the non-returning path is now returning thanks to the trailing `return`.

```lua
if c then
  throw x
end
return y
```
This `if` could be considered a free statement or a returning statement, since the trailing statements are returning. Regardless, the semantics of the whole block are the same.

```lua
if c then
  throw x
else
  throw y
end
return z
```
This `if` is a throwing statement. The trailing `return` is ignored.