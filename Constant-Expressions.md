[[The Language Reference]] - [[Constant Expressions]]

Constant expressions are a combination of constant numeric terms. Depending on their use, expressions are sometimes constrained to 8-bit unsigned integers between `0 .. 255`, but they are otherwise forced to be in the 16-bit unsigned range `0 .. 65536`. This limit depends on context, but the compiler will error if an operation will overflow its allowed range in a particular context, so no mistakes go unnoticed.

Constant expressions can consist of terms, and (optionally) operations between those terms.

Terms
-----
Terms can be literal [[integer values|Integer Literals]], the offsets of [[variables|Variable Definitions]] or [[labels|Label Definitions]], or the values of [[named constants|Constant Definitions]].

Binary Operators
----------------
The following operators are supported for constant expressions.

* `a + b` - Addition
* `a - b` - Subtraction
* `a * b` - Multiplication
* `a / b` - Division
* `a % b` - Modulo
* `a | b` - Bitwise OR
* `a & b` - Bitwise AND
* `a ^ b` - Bitwise XOR
* `a << b` - Bitwise Shift Left
* `a >> b` - Bitwise Shift Right
* `a < b` - Less-Than comparison
* `a <= b` - Less-Than-or-Equal comparison
* `a > b` - Greater-Than comparison
* `a >= b` - Greater-Than-or-Equal Comparison
* `a = b` - Equality Comparison
* `a <> b` - Inequality Comparison
* `a || b` - Logical OR (shortcircuited)
* `a && b` - Logical AND (shortcircuited)

Unary Operators
---------------
* `( expr )` - Brackets
* `!expr` - Logical NOT
* `<expr` - Mask Low Byte (equivalent to `expr & 0xFF`)
* `>expr` - Mask High Byte (equivalent to `expr >> 8`)

Precedence
----------
The precedence for these is the same as C, for better or worse (highest precedence to lowest):

* `( expr )` - Brackets
* `!`, `<`, `>` - Unary (right-to-left)
* `*`,  `/`,  `%` - Multiplication and Division (left-to-right)
* `+`,  `-` - Addition and Subtraction (left-to-right)
* `<<` `>>` - Shifting (left-to-right)
* `<` `<=` `<>` `>` `>=` `=` - Comparison (left-to-right)
* `&` - Bitwise AND (left-to-right)
* `^` - Bitwise XOR (left-to-right)
* `|` - Bitwise OR (left-to-right)
* `&&` - Logical AND (left-to-right)
* `||` - Logical OR (left-to-right)