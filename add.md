[[The Language Reference]] - [[Instructions]] - [[add]]

The code <code>a: add <em>src</em></code> is shorthand for <code>p: unset carry; a: addc <em>src</em></code>. It has the effect of adding without the <code>carry</code> of a previous calculation. See [[addc]] for what kinds of <em>src</em> are valid arguments.

**See also:** [[sub]], [[addc]], [[subc]]