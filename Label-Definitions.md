[[The Language Reference]] - [[Label Definitions]]

Label definitions are used to create named markers that label a particular piece of code. These are commonly used with `goto` and `call` statements, and for labelling the handlers used by the interrupt table at `0xFFFA`, among other things. This is accomplished by a statement of the form `def name:` directly before a piece of code, where **name** is an identifier for what to call the label. The label exists throughout its enclosed scope, and can be referenced both above above and below its declaration point within that scope.

A label is given a value based on the where it is defined within the bank, with statements and relocation directives affecting the exact value.

Example
-------
This uses some label definitions:

    def reset: begin
        p: unset decimal, set interrupt
        x: get #0xFF, put s, inc
        def wait_for_vbl:
            a: bit @0x2002
            goto wait_for_vbl when not negative
        def wait_for_vbl2:
            a: bit @0x2002
            goto wait_for_vbl2 when not negative
        def clear_ram:
            a: get #0, put @0x000[x], @0x100[x], @0x300[x], 0x400[x]
            a: get #0xfe, put @0x200[x]
            x: inc
            goto clear_ram when when not zero
        def loop:
            goto loop
    end