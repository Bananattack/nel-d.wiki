[[The Language Reference]] - [[Instructions]] - [[sub]]

The code <code>a: sub <em>src</em></code> is shorthand for <code>p: set carry; a: subc <em>src</em></code>. It has the effect of subtracing without the borrow (which is 1 - <code>carry</code>) of a previous calculation. See [[subc]] for what kinds of <em>src</em> are valid arguments.

**See also:** [[add]], [[addc]], [[subc]], [[cmp]]