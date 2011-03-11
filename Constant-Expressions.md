[[The Language Reference]] - [[Constant Expressions]]

Constant expressions are a combination of constant numeric terms. Depending on their use, expressions are sometimes constrained to 8-bit unsigned integers between `0 .. 255`, but they are otherwise forced to be in the 16-bit unsigned range `0 .. 65536`. This limit depends on context, but the compiler will error if an operation will overflow its allowed range in a particular context, so no mistakes go unnoticed.

Constant expressions can consist of terms, and (optionally) operations between those terms. Terms can be [[integers|Integer Literals]], the offsets of [[variables|Variable Definitions]] and [[labels|Label Definitions]], and the values of [[named constants|Constant Definitions]].

Binary Operators
----------------
The following operators are supported for constant expressions.

* `a + b`: addition
* `a - b`: subtraction
* `a * b`: multiplication
* `a / b`: division
* `a % b`: modulo
* `a | b`: bitwise or
* `a & b`: bitwise and
* `a ^ b`: bitwise xor
* `a << b`: bitwise shift left
* `a >> b`: bitwise shift right
* `a < b`: less than comparison
* `a <= b`: less than or equal comparison
* `a > b`: greater than comparison
* `a >= b`: greater than or equal comparison
* `a = b`: equality comparison
* `a <> b`: inequality comparison
* `a || b`: logical or (shortcircuited)
* `a && b`: logical and (shortcircuited)

Unary Operators
---------------
* `( expr )`: brackets
* `!expr`: logical not
* `<expr`: mask low (equivalent to `expr & 0xFF`)
* `>expr`: mask high (equivalent to `expr >> 8`)

Precedence
----------
The precedence for these is the same as C, for better or worse (highest precedence to lowest):

* `( expr )` `!` `<` `>` unary
* `*`  `/`  `%`
* `+`  `-`
* `<<` `>>`
* `<` `<=` `<>` `>` `>=` `=`
* `&`
* `^`
* `|`
* `&&`
* `||`