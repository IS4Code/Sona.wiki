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

The last component, after `:`, is the format specification. It takes one of the following forms:
* A C-style format, as a sequence of the form <code>[<i>flags</i>][<i>width</i>][.<i>precision</i>]<i>type</i></code>. The *type* is indicated by a single letter and restricts the accepted type of the interpolated value, making it type-checked. As the other components are optional, any single letter matches this form. More information about this kind of format can be found [here](https://learn.microsoft.com/en-us/dotnet/fsharp/language-reference/plaintext-formatting#format-specifiers-for-printf).
* A string, verbatim string, or a character literal (optionally surrounded by whitespace), containing the .NET-style format. This kind of format is not type-checked, and uses the value's implementation of `ToString`. Overview of the supported format strings is found [here](https://learn.microsoft.com/en-us/dotnet/standard/base-types/composite-formatting#format-string-component). It is recommended to use a character literal for standard format strings when possible, and a string for custom format strings, even if they consist of a single character.
