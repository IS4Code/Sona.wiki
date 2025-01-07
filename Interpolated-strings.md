Interpolated strings are strings that contain dynamic parts that are expressed directly as embedded expressions. The results of the expressions can be optionally formatted using a special format string.

### Syntax
```antlr
interpolated_string:
 '$"' (string_part | '{{' | '}}' | interpolation)* '"';

verbatim_interpolated_string:
  ('$@"' | '@$"') (verbatim_string_part | '{{' | '}}' | interpolation)* '"';

interpolation:
  '{' expression (',' alignment)? (':' (checked_format | unchecked_format)) '}';
```
The syntax for interpolated strings is derived from that of regular strings, with a preceding `$` character. Inside the string, <code>{<i>expression</i>}</code> is used to embed a dynamically-computed value between the surrounding parts of the string. Literal characters `{` and `}` are escaped by doubling them (even in a verbatim string).

The `,` and `:` characters in an interpolation are followed by the alignment and format specification. Other occurrences of these characters in the interpolation are invalid and must be wrapped in parentheses. All other pieces of syntax are valid in an interpolation, even other strings.

The interpolation expression may be followed by alignment, consisting of a single integer indicating the number of spaces to fit in (positive if spaces are added to the right, negative if to the left).

The last component, after `:`, is the format specification. It takes one of the following forms, in this priority:
* An [F#-style format](https://learn.microsoft.com/en-us/dotnet/fsharp/language-reference/plaintext-formatting#format-specifiers-for-printf), as a sequence of the form <code>[<i>flags</i>][<i>width</i>][.<i>precision</i>]<i>type</i></code>. The *type* is indicated by a single letter and constrains the type of the interpolated value. As the other components are optional, any single letter matches this form. Unlike in F#, `%` is not used to indicate this form (and has no special meaning within interpolated strings altogether).
* A [standard](https://learn.microsoft.com/en-us/dotnet/standard/base-types/standard-numeric-format-strings) or [custom numeric format](https://learn.microsoft.com/en-us/dotnet/standard/base-types/custom-numeric-format-strings), constraining the type of the interpolation to a number. The format is further restricted to avoid potential sources of errors or confusion with other formats:
  * The precision specifier in the standard format is restricted to a maximum of 99. (`G100` is invalid.)
  * In the custom format, the integral part (before the decimal point) must contain at least one `0` or `#` specifier. (`.0` is invalid.)
  * The `,` specifier, when used to separate groups, must be surrounded on both sides by `0` or `#`. (`0,,0.0` is invalid.) When used as a scaling specifier, it must not be interrupted by any other character, and must be placed immediately to the left of the decimal point, or where the decimal point would be. (`0, ,.0` or `0.0,,,` is invalid.)
  * The decimal point character (`.`) may appear unescaped at most once, and must be immediately followed by a `0` or `#` character. (`0.0.0` or `0.` is invalid.)
  * The `0` specifiers must be all clustered around the decimal point with respect to the `#` specifiers. (`0#` or `#.#0` is invalid.)
  * The `e` or `E` custom specifier may not be placed before the decimal point and may appear only once. (`0e0.0` is invalid.)
  * The `%` or `‰` character may appear unescaped at most once, and must be located at the edge of a section. (`0%.0` is invalid.)
  * The number of `;`-separated sections is limited to 3. The `;` character may not appear unescaped anywhere else in the format. (`0;0;0;0` is invalid.)
  * The only non-specifier characters that are allowed are `+`, `-`, whitespace, and `\`, escaping the character that follows it.
* A character literal, denoting a single-character standard [.NET-style format](https://learn.microsoft.com/en-us/dotnet/standard/base-types/composite-formatting#format-string-component). The character must be a letter, otherwise it is invalid. Both this and the following kind of format is not type-checked, and uses the value's implementation of `ToString`.
* A string or a verbatim string, denoting a custom .NET-style format, or a standard format with 2 or more characters. If the string contains a single letter, it is prepended with `%`.
