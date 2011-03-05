[[The Language Reference]] - [[Constant Expressions]]

Constant expressions are a combination of constant numeric terms. Depending on their use, expressions are sometimes constrained to 8-bit unsigned integers between `0 .. 255`, but they are otherwise forced to be in the 16-bit unsigned range `0 .. 65536`. This limit depends on context, but the compiler will error if an operation will overflow its allowed range in a particular context, so no mistakes go unnoticed.

Constant expressions can consist of terms, and (optionally) operations between those terms. Terms can be [[integers|Integer Literals]], the offsets of [[variables|Variable Definitions]] and [[labels|Label Definitions]], and the values of [[named constants|Constant Definitions]].

Operators
---------
The following operators are supported for constant expressions.

* `+`: addition
* `-`: subtraction
* `*`: multiplication
* `/`: division
* `%`: modulo
* `|`: bitwise or
* `&`: bitwise and
* `^`: bitwise xor
* `<<`: logical bitwise shift left
* `>>`: logical bitwise shift right
Operations at the moment are only binary operations. This means that unary negation (logical or arithmetic), does not exist. But you can do everything without this, with a bit of xor `^` magic instead.

Precedence
----------
The precedence for these is the same as C, for better or worse (highest precedence to lowest):

* `*`  `/`  `%`
* `+`  `-`
* `<<` `>>`
* `&`
* `^`
* `|`

Grouping
--------
Use brackets `(` and `)` to group arithmetic terms together, which will affect evaluation order.