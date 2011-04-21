[[The Language Reference]] - [[Subroutines]]

The `call location` statement is quite similar to `goto location` (see [[Branches]]), but it pushes an address on the stack, so it can later pull that off the stack, and `return` to the point directly after the call.

This is useful for the purpose of having structured subroutines and reducing code repetition. A piece of code can set a few "parameter" variables, then `call subroutine`, and the *subroutine* will work, and <code>return</code> when it's done.</p>

The `call label` statement has opcode `0x20` and 6502 mnemonic `jsr`, and the `return` statement has opcode `0x60` and 6502 mnemonic `rts`.

The stack value pushed by the `call` is specifically equal to the (program counter - 1), which might seem strange to some (blame 6502 designers for that), but thankfully `return` expects it in this format, and will correctly point to the instruction after the `call` when a `return` is complete.

Example
-------
Here's a cheesy example of a summation function using subroutines:

    ram 0x00: var i, j : byte

    // Adds i and j, and puts the result in i.
    def sum:
        a: get @i, add @j, put @i
        return
        
    def two_plus_three:
        a: get #2, put @i, get #3, put @j
        call sum // after this, @i should contain the value 5.
        return