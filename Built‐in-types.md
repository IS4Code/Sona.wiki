Each code element capable of storing a value has an associated type that indicates the allowed runtime type of the values stored in it. This type may be stated explicitly, but it may also be inferred partially or fully from the usage of the element, and therefore can be in many cases omitted completely.

If a named code element needs to be assigned a type manually, it usually goes after it, separated using `as`:
```fsharp
// Explicit type
let a as int = 30

// The type is inferred from the value
let b = 30
```
There is no difference at runtime between these two variables ‒ in the latter case, the compiler can infer that the type is also `int` from the value assigned to the variable.

* [Named types](#named-types)
* [`unit`](#unit)
* [Tuples](#tuples)

## Named types

There are several types that are identified using a keyword and correspond to a .NET runtime type:

<table>
<tr><th>Keyword</th><th>.NET type</th></tr>
<tr>
<th><code>bool</code></th><td><a href="https://learn.microsoft.com/en-us/dotnet/api/system.boolean"><code>System.Boolean</code></a></td>
</tr>
<tr>
<th><code>int</code></th><td><a href="https://learn.microsoft.com/en-us/dotnet/api/system.int32"><code>System.Int32</code></a></td>
</tr>
<tr>
<th><code>uint</code></th><td><a href="https://learn.microsoft.com/en-us/dotnet/api/system.uint32"><code>System.UInt32</code></a></td>
</tr>
<tr>
<th><code>float</code></th><td><a href="https://learn.microsoft.com/en-us/dotnet/api/system.double"><code>System.Double</code></a></td>
</tr>
<tr>
<th><code>char</code></th><td><a href="https://learn.microsoft.com/en-us/dotnet/api/system.char"><code>System.Char</code></a></td>
</tr>
<tr>
<th><code>string</code></th><td><a href="https://learn.microsoft.com/en-us/dotnet/api/system.string"><code>System.String</code></a></td>
</tr>
<tr>
<th><code>object</code></th><td><a href="https://learn.microsoft.com/en-us/dotnet/api/system.object"><code>System.Object</code></a></td>
</tr>
<tr>
<th><code>void</code></th><td><a href="https://learn.microsoft.com/en-us/dotnet/api/system.void"><code>System.Void</code></a></td>
</tr>
<tr>
<th><code>exception</code></th><td><a href="https://learn.microsoft.com/en-us/dotnet/api/system.exception"><code>System.Exception</code></a></td>
</tr>
</table>

In expressions, these types must be followed by either a single expression (optionally in parentheses) or function call arguments. When followed by a single value, some of these types have different semantics than just calling the type's constructor:
* `bool`, `int`, `uint`, `float`, `char`, and `string` attempt a *conversion* of the value to the target type. This conversion may result in an exception on failure, which can be amended by using `?` ‒ for example, `int? x` attempts a conversion of `x` to `int` and results in a value of type `int?` indicating whether the conversion succeeded.
* `object` boxes the value (casts it to `object`), equivalent to calling `box`.
* `void` evaluates the expression but results in `unit`, equivalent to calling `ignore`.

## `unit`

The `unit` type is a special type with only one value ‒ `unit`. This type is used in all locations where a type is required but its value is meaningless, such as when returning from a function without a value.

An unrelated use of the `unit` keyword is also to define and refer to units of measurement.

## Tuples

Tuples aggregate several values (of possibly distinct types) together, in a particular order:
```fs
let tuple as (int, char, bool) = (20, 'x', true)
```
Tuples are constructed by grouping two or more values in parentheses, separated by commas. The built-in tuple type is likewise identified in the same way.

```antlr
tuple:
  '(' ('as' ('class' | 'struct' | 'new') ';'?)? element (',' element)+ ')';
```

By default, the tuple syntax identifies a value type (`struct`), implemented by `System.ValueTuple`. This is however possible to change by using a specialized syntax, or `#pragma tuple`:
```fs
#pragma tuple class
// Implemented as System.Tuple, a reference type
var tuple as (int, int) = (1, 2)
// Explicit syntax, same type
tuple = (as class; 5, 10)
// Implemented as a value type, an error
tuple = (as struct; 5, 10)
```
A value tuple cannot be assigned to a reference tuple, because such assignment would need to form new identity for the tuple, and could lead to surprising results from code that relies on reference equality of tuples. Assignment is however possible in the opposite direction (i.e. reference tuple to value tuple) because the target type does not distinguish identity.

In expressions, `as new` can be used to differentiate a tuple from other pieces of similar-looking syntax, such as function arguments. The spread syntax (`..`) can also be used to place the contents of one tuple into another.