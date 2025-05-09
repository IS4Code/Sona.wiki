## Operator precedence
This table lists all the operators in the language, from the lowest priority to the highest.

<table>
<tr>
<th>Category</th>
<th colspan="4">Operators</th>
<th>Associativity</th>
</tr>
<tr>
<th>Logical</th>
<th><code>and</code></th>
<th><code>or</code></th>
<th><code>not</code></th>
<th><code>if</code>…<code>elseif</code>…<code>else</code></th>
<td>Mutually nonassociative*</td>
</tr>
<tr>
<th rowspan="2">Boolean</th>
<th colspan="4"><code>||</code></th>
<td rowspan="2">Left</th>
</tr>
<tr>
<th colspan="4"><code>&&</code></th>
</tr>
<tr>
<th>Relational</th>
<th colspan="4"><code>==</code>, <code>!=</code>, <code>~=</code>, <code>&lt;</code>, <code>&lt;=</code>, <code>&gt;</code>, <code>&gt;=</code></th>
<td>Nonassociative**</td>
</tr>
<tr>
<th>Coalesce</th>
<th colspan="4"><code>??</code></th>
<td>Right</td>
</tr>
<tr>
<th>Range/concatenation</th>
<th colspan="4"><code>..</code></th>
<td>Left</td>
</tr>
<tr>
<th rowspan="4">Bitwise/functional</th>
<th colspan="4"><code>|</code></th>
<td>Left</td>
</tr>
<tr>
<th colspan="4"><code>^</code></th>
<td>Right</td>
</tr>
<tr>
<th colspan="4"><code>&</code></th>
<td rowspan="2">Left</td>
</tr>
<tr>
<th colspan="4"><code>&lt;&lt;</code>, <code>&gt;&gt;</code></th>
</tr>
<tr>
<th rowspan="2">Arithmetic</th>
<th colspan="4"><code>+</code>, <code>-</code></th>
<td rowspan="2">Left</td>
</tr>
<tr>
<th colspan="4"><code>*</code>, <code>/</code>, <code>%</code></th>
</tr>
<tr>
<th>Postfix</th>
<th colspan="4"><code>as</code>, <code>with</code></th>
<td>Left</td>
</tr>
<tr>
<th>Conversion</th>
<th colspan="4"><code>some</code>, <code>widen</code>, <code>narrow</code>, <code>follow</code>, <code>enum</code>,<br><code>implicit</code>, <code>explicit</code>, <a href="built‐in-types#named-types">type conversions</a></th>
<td rowspan="2"><i>Not applicable</i>***</td>
</tr>
<tr>
<th>Unary</th>
<th colspan="4"><code>+</code>, <code>-</code>, <code>~</code>, <code>!</code>, <code>#</code></th>
</tr>
<tr>
<th rowspan="2">Member access</th>
<th colspan="4"><code>?</code></th>
<td>Right****</td>
</tr>
<tr>
<th colspan="4"><code>.</code>, <code>:</code>, <code>(</code>…<code>)</code>, <code>[</code>…<code>]</code></th>
<td>Left</td>
</tr>
</table>
* Logical operators cannot be mixed in situations where the precedence could affect the result, e.g. <code>a and b or c</code> is not allowed. For this reason <code>not a and b</code> is prohibited but <code>a and not b</code> is not. Individual logical operators themselves are left-associative.<br>
** Multiple relational operators in a row (such as <code>a &gt; b &gt; c</code>) are prohibited.<br>
*** Unary operators do not have well-defined associativity.<br>
**** The conditional member access operator (<code>?</code>) must be followed by a normal member access operator and causes it and all other following member access to be conditionally evaluated.