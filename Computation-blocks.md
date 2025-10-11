Computation blocks offer a general way to extend the capability of statements and expressions within a particular scope, by interpreting these operations within a particular workflow. Depending on the design of such a workflow (represented by a pre-existing builder object), simple code may express complex semantics such as asynchronous continuations, parallelism, option binding, or any other sort of monadic operation.

Computation blocks are operated using a combination of the `with` statement and the `follow` statement/pseudo-operator.

## `with`
The `with` statement (not to be confused with the [`with` operator](Symbols-and-operators#with) or the [`with` pattern](Patterns#member-testing-patterns)) is used to transform the current scope into an isolated computation block. This has the following effects:
* The expression following `with` is evaluated and used to retrieve a _builder_ object that defines the computation type and its operations.
* The `follow` operator becomes available (and possibly other custom operations via new statements), translated into method calls on the builder.
* The whole block starting from the `with` statement up until the end of the scope becomes the result of the block, as if `return` was called instead of `with`. This object corresponds to the operations performed in the block, or their result, in a manner defined by the workflow.
* Since there is no requirement that the code following `with` is executed at the point the result is created, it is not possible to have any additional statements following the whole block containing the `with` statement.

### Syntax
```antlr
with_statement:
  'with' expression;
```

### Example
The most common usage of computation blocks is for asynchronous programmings. The monadic bind operation invoked via `follow` is generally called "await" in this context, and represents scheduling the next piece of code to be executed only when another asynchronous operation completes:
```vb
function messages()
  with async

  echo "Start"
  follow Async.Sleep(1000)
  echo "After 1 second"
  follow Async.Sleep(2000)
  echo "After 2 seconds"
end
```
The `async` workflow supports controlling many aspects of the asynchronous operation, including lazy execution and cancellation. By default, objects created via `async` need to be explicitly executed:
```vb
let t = messages()
// No execution yet
Async.StartImmediate(t)
// "Start" shown
```

## `follow`
The `follow` keyword is usable both as a single statement, and as a part of other statements, to invoke the monadic "bind" operation using the workflow previously set via `with`. It receives a single argument that is a "wrapped" object (such as an asynchronous operation), and it "unwraps" it (e.g. retrieves its result).

### Syntax
```antlr
follow_statement:
  'follow' expression;

follow_discard_statement:
  'follow' member_expression '!';

follow_expression:
  'follow' unary_expression;
```

Each usage of `follow` is used for a different purpose:
* As a simple statement, the unwrapped value must be of type `unit`. This is analogous to an asynchronous operation with no direct result, or an option type indicating the presence of a value but not necessarily the value itself, and so on.
* When the statement is followed by `!` (if unary operators are necessary, the expression must be in parentheses), the result of the operation is explicitly discarded, even if it is non-`unit`.
* As an expression, this pseudo-operator is usable only:
  * As the immediate argument of `return`, `yield`, `yield return`, or `continue`.
  * As the immediately assigned value in an assignment statement, variable declaration, [`if let`](Control-statements#if) or [`while let`](Control-statements#while). If multiple variables are declared in a single statement, all of their initialisation expressions must use `follow`.
  * As the condition in `if`, `while`, or `repeat…until`, the tested value in `switch`, and the collection in `for…in`. In most of these situations, the support is just syntactic sugar over assigning the value first to a variable and then using it.