Integers, as referred to in this manual, describe a specific (unsigned) subset of the integers, consisting of positive numbers and the number zero. Depending on their use, these literals are sometimes constrained to 8-bit unsigned integers between `0 .. 255`, but they are otherwise forced to be in the 16-bit unsigned range `0 .. 65536`. This limitation depends on context (as one example of several, [[Addressing Modes|Registers & Memory Addressing Modes]]), but should make sense for the most part. In the case of a constant overflow, the compiler will raise an error.

Decimal Integers
----------------
Decimal (base-10) integers are the most straightforward, and consist simply of of the digits `0 .. 9`.

Hexadecimal Integers
--------------------
Hexadecimal (base-16) integers consist of the prefix `0x`, followed by digits `0 .. 9` / `A .. F` / `a .. f`.

Binary Integers
--------------------
Binary (base-2) integers consist of the prefix `0b`, followed by digits `0 .. 1`.