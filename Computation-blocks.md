Computation blocks offer a general way to extend the capability of statements and expressions within a particular scope, by interpreting these operations using a particular workflow. Depending on the design of such a workflow (represented by a pre-existing builder object), simple code may express complex semantics such as asynchronous continuations, parallelism, option binding, or any other sort of monadic operation.

There are several special statements whose use is facilitated in computation blocks, namely:
* [`with`](#with) ‒ used to "enter" a computation block, using its argument as the new builder. Also present in statements `follow with` and `yield with`.
* [`follow`](#follow) ‒ generalized "await". Also available in combination with individual other statements as a pseudo-operator.
* [`yield`](#yield) ‒ outputs a value out from the computation. Also similar to `yield return` and `yield break`, even though those are technically different.
* The builder may also define any other operations, which are exposed as custom unqualified statements, and is also responsible for interpreting statements like `return`, `try`, `while`, etc.

### Computation modes

Computations operate in one of two modes, single-valued or sequence-like, and may utilize either the default (global) builder, or any existing object, given as the argument to `with`.

The single-valued mode is the initial mode of any isolated block of code (a package, function, `inline` statement, etc.), and has the following properties:
* `return` is supported in all positions, stopping execution when used and providing the final value of the block.
* If no `return` is encountered by the end of the block, an implicit `return` is provided with an empty value (either `unit` or `none` when inside an [optional function](Declarations#optional-return)).
* `yield break` is supported only as the final statement in the block and prevents the implicit `return`.

The sequence-like mode is enabled by `{`…`}` and `[`…`]` used for collection construction, after `with..`, and in iterator functions:
* `yield break` is supported everywhere to terminate the sequence. Its use is implicit at the end of the block.
* `return` is not supported. To refer to the builder's implementation of `Return`, `yield return` must be used instead, but it does not stop the execution.
* If no custom builder is provided, the block results in an object of type `..` (a sequence), lazily executed.

Importantly, the mode of execution itself does not affect whether `return`, `yield`, or `follow` is available in the first place, as this is what the builder object decides. By default (or after `with()` or `with..()`) the default (global) builder is used, which defines `follow` for a few common types, such as:
* For asynchronous operations, it pauses the current thread until a value is produced.
* For option-like objects, it unwraps the value or throws an exception if there is none.
* For sequences, it expects a single element and retrieves it.

Note that these operations (implemented by calling `Sona.Runtime.Computations.global.ReturnFrom`) are meant to be used only for exposing values from computations in top-level code, as the side effects may otherwise be undesirable.

## `follow`
The `follow` keyword is usable both as a single statement, and as a part of some additional statements, to "unwrap" its sole argument in a way determined completely by the workflow previously entered via [`with`](#with). This generally corresponds to evaluating any operations left to be performed by the argument, waiting for their result, or exiting early if no result is present.

The name of this keyword is modelled after "await" in other languages, but meant to denote an action that is deliberately vague in terms of spatial, temporal, or existential definiteness. Unlike "unwrap" in some languages, `follow` "always succeeds" since situations that may be considered "exceptional" (such as a value not being present) are nonetheless valid (and handled by the builder).

There is no guarantee that any remaining code after `follow` executes immediately or even at most once. This is because the code is internally wrapped in a separate function and given to the `Bind` operation on the builder object, together with the argument of `follow`, leaving it to the builder to decide when and how many times the function shall be called.

### Syntax
```antlr
follow_statement:
  'follow' (expression | member_expression '!') (',' (expression | member_expression '!'))*;

follow_expression:
  'follow' unary_expression;
```

Each version of `follow` is used for a different purpose:
* As a simple statement, the unwrapped value must be of type `unit`. This is analogous to an asynchronous operation with no direct result, or an option type indicating the presence of a value but not necessarily the value itself, and so on.
* When the statement is followed by `!` (if operators are necessary, the expression must be in parentheses), the result of the operation is explicitly discarded, even if it is non-`unit`.
* The statement form allows multiple operands, but only when the workflow supports binding to multiple computations at once.
* As an expression, this pseudo-operator is usable only:
  * As the immediate argument of `return`, `yield`, `yield return`, or `continue`.
  * As the immediately assigned value in an assignment statement, variable declaration, [`if let`](Control-statements#if) or [`while let`](Control-statements#while).
  * As an element in a collection construction with a builder.
  * As the condition in `if`, `while`, or `repeat…until`, the tested value in `switch`, and the collection in `for…in`. In most of these situations, the support is just syntactic sugar over assigning the value first to a variable and then using it.

### Example
The most common usage of computation blocks is for asynchronous programming. The monadic bind operation invoked via `follow` is generally called "await" in such contexts, and represents scheduling the next piece of code to be executed only when another asynchronous operation completes:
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

## `with`
The `with` statement (not to be confused with the [`with` operator](Symbols-and-operators#with) or the [`with` pattern](Patterns#member-testing-patterns)) is used to transform the current scope into an isolated computation block. This causes the use of [`follow`](#follow) and [`yield`](#yield) (and possibly other custom operations usable as statements) to be translated into method calls on a _builder object_, retrieved by evaluating the expression after `with`.

### Syntax
```antlr
with_statement:
  ('follow' | 'yield')? 'with' '..'? (expression | '(' ')');
```

The argument of `with` affects the [mode](#computation-modes) in which the statements after it operate ‒ if `..` is used, the rest of the block is treated as a sequence of values, with no final value (`return` is disabled). If `()` is used, the default builder is used, switching to the immediate implementation of `follow`, and interpreting `yield` as creating simple sequences (type `..`).

The permitted usage of this statement depends on its actual form (`with`, `follow with`, etc.):
* Without any other modifier prior to `with`, the whole block starting from the `with` statement up until the end of the scope becomes the result of the outer block, as if `return` was called instead of `with`. This object corresponds to the operations performed in the block, or their result, in a manner defined by the workflow. Additionally, since there is no requirement that the code following `with` is executed at the point the result is created, it is not possible to have any additional statements following the whole block containing the `with` statement, unless the inner block is properly terminated. A `with` block also cannot be in a `try` block (or an implicit `try` created by `use`) because its effect cannot be observed from within the workflow. To bypass these restrictions and make returning explicit, `return inline do with` can be used to open a new isolated block as the returned expression, or one of the other combining keywords can be used.
* The `follow with` statement combines both `follow` and `with` into a statement that can serve as a shorthand for `follow inline do with`, i.e. executes the rest of the block in the requested workflow, but continues the original code when it finishes. This has the benefit of exposing any side effects and flow control from inside of the computation block to the outside ‒ using `return`, `break`, or `continue` affects the enclosing blocks naturally. Use of this statement is possible only when the outer workflow supports `follow` on the wrapper type of the inner workflow, and safe only if it guarantees the code will be executed fully before execution moves to the remaining code.
* The `yield with` statement is a combination of `yield..` and `with`, i.e. it executes `yield..` in the outer computation, taking the object produced by the inner computation. It has otherwise the same guarantees and requirements as `follow with`.

### Examples
The following two pieces of code are equivalent and illustrate the semantics of `with`:
```vb
function messages()
  echo "Before"
  with async
  echo "Start"
  follow Async.Sleep(1000)
  echo "After 1 second"
  follow Async.Sleep(2000)
  echo "After 2 seconds"
end
```
```vb
function messages()
  echo "Before"
  return inline do with async
    echo "Start"
    follow Async.Sleep(1000)
    echo "After 1 second"
    follow Async.Sleep(2000)
    echo "After 2 seconds"
  end
end
```
<details>
  <summary>F# source</summary>

```fs
let messages() =
  printfn "Before"
  async { 
    printfn "Start"
    let! () = Async.Sleep(1000)
    printfn "After 1 second"
    let! () = Async.Sleep(2000)
    printfn "After 2 seconds"
    return ()
  }
```

</details>

Up until `with`, the function's body proceeds as usual and evaluates immediately. The `with` statement forms a boundary between the previous code and the code "inside" the computation, leaving it up to the consumer of the function to observe the effects of the code inside the computation (especially if it is lazily evaluated). For this reason, `try` and `use` around `with` is explicitly prohibited, since it cannot take the inside code into account:
```vb
function messages()
  try
    with async
    follow Async.Sleep(1000)
    throw "Error"
  finally
    echo "Done"
  end
end
```
Since `with` has `return` semantics, the `try`/`finally` block would only enclose the `return`, printing "Done" immediately. To prevent mistakes like this, such constructions are prohibited ‒ it is best to place `with` immediately at the start of the function (even on the same line, e.g. `function f() with async`) so that these issues are not encountered.

For similar reasons, escaping a computation to normal code is prohibited:
```vb
function f(a)
  if a then
    with async
    follow Async.Sleep(1000)
  end
  echo "Done"
end
```
This code is conditionally entering the `async` workflow, but after the `if` block, it would "escape" the workflow. This is not possible in general ‒ the other branch still needs to produce an `Async<>` value, but even if it could somehow, there is a high chance the semantics will be incorrect. In such a case, `return inline do` must be used instead if this outcome is desirable.

### Collections

The `with` statement is also recognized as the first part of a sequence expression (`{`…`}`), with the semantics equivalent to a combination of the usual `with` statement and sequence expressions. This can be used to form a sequence of a particular concrete type, for example (using the [`taskSeq`](https://www.nuget.org/packages/FSharp.Control.TaskSeq) implementation), these two code pieces are equivalent:
```vb
return { with taskSeq; 1, 2, 3 }
```
```vb
return inline do
  with.. taskSeq
  yield 1
  yield 2
  yield 3
end
```

## Workflows

Several pre-existing builders are exposed to be used as specialized workflows.

### Single-valued
These workflows do not have any sensible implementation of `yield`.

* `option` ‒ operates on the reference type `option<>` type. Binding on a non-existent value exits early.
* `voption` ‒ operates on the value type `voption<>` type (the default), with the same flow semantics.
* `result<TError>` ‒ operates on the `Result<, TError>` type. Binding on an error result exits early with the error.
* `errorResult<TResult>` ‒ operates on the `Result<TResult,>` type. The flow semantics are inverted: early exit happens only on success values, which can be perceived as providing fallback in case of different error conditions (with the roles of `Result<,>`'s states swapped).
* `immediate` ‒ an intentionally bare workflow that provides no sensible `follow` implementation.
* `delayed` ‒ a simple derivation of `immediate` that builds a function that runs the code instead.
* `global` ‒ the global builder, with trivial `follow` support for many computation types.
* `parallel` ‒ a similar derivation that offers a parallelized implementation of `for`. Code that is not parallelizable produces a compile-time error.
* `parallelOptions(options)` ‒ a parameterized workflow using an instance of [`System.Threading.Tasks.ParallelOptions`](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.paralleloptions).

### Sequence-like
These workflows do not have any sensible implementation of `return`.

* `sequence` ‒ builds a sequence, similarly to creating a normal collection or using `with..()`, but using a dedicated builder, which might be useful for parameterized builders.
* `sequenceVia(builder)` ‒ builds a universal sequence, a sequence where transitions from one elements to the next are computations themselves.
* `list<T>` ‒ builds a `list<T>` out of yielded elements.
* `array<T>` ‒ builds a single-dimensional array out of yielded elements.
* `stringBuilder` ‒ builds a `string` out of individual yielded chunks. The yielded values are processed as if they were calls to `Append`.

### Hybrid
These workflows support both `yield` and `return`, with different semantics.

* `coroutine` ‒ builds a [coroutine](Coroutines), a resumable piece of execution.