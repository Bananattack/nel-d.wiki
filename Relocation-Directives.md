[[The Language Reference]] - [[Relocation Directives]]

Relocation directives affect what memory area of ROM to write to or where to reserve RAM, and as a side-effect, will affect what locations that labels will end up pointing to. These become fairly important, because they set the locations in ROM for code and data statements, and addresses to maintain for variable definitions.

Bank Selection
--------------
Bank selection can be accomplished by `rom bank b, loc:`, where **b** is the 8KB bank to choose, and **loc** is the location to start the program counter within that bank. What values of **b** are valid depends on how many *prg* and *chr* banks there are in the cart (see [[The Header Directive]]), with the valid range being 0 <= **b** < (*prg* * 2 + *chr*) banks. **loc** is an unsigned 16-bit expression in the range `0 .. 65535`.

ROM Relocation
--------------
Once a bank has been selected, the position in ROM may be relocated as desired, with a `rom loc:` directive. Advancing positions like this will automatically pad the gap between the old program counter and **loc** with filler data. **loc** is an unsigned 16-bit expression in the range `0 .. 65535`, which must be greater than the current value of the internal program counter (You cannot move backwards in a bank).

RAM Relocation
--------------
The RAM position can also be modified. This is done by a `ram loc:` statement. This changes the location from which the internal RAM counter, which is used to allocate static space for variables. **loc** is an unsigned 16-bit expression in the range `0 .. 65535`.

Example
-------
Here is an example with each kind of relocation directive being utilized:

    ram 0x00:
        var playerX, playerY : word
    ram 0x200:
        var sprite_data : byte[256]
    rom bank 0, 0xC000:    
        def reset:
            // ... code here
        def nmi:
            // ... code here
        def irq:
            // ... code here
        
    rom bank 1, 0xE000:
        def text: byte: 'Hello world!\n', 0
    rom 0xFFFA:
        word: nmi, reset, irq