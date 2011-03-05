[[The Language Reference]] - [[Instructions]] - [[neg]]

The command <code>a: neg</code> performs a arithmetic negation (two's complement) on the value of `a`, which may be useful for representing signed numbers. It is shorthand for the instruction sequence <code>p: unset carry; a: xor #0xff, addc #1</code>.

**See also:** [[not]]