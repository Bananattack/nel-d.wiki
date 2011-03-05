[[The Language Reference]] - [[Instructions]] - [[neg]]

The command <code>a: neg</code> performs a arithmetic negation (two's complement) on the value of `a`. It is shorthand for <code>p: unset carry; a: xor #0xff, addc #1</code>.

**See also:** [[not]]