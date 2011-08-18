[[The Language Reference]] - [[Variable Definitions]]

Variable definitions are used to reserve a space in RAM that may be read or written to. They have the following syntax: `var name, name, ... name : storage`, where **name** is what to call each variable being defined, and **storage** is either `byte` (1 byte) or `word` (2 byte). The **storage** type can additionally be followed by an *element count* in square brackets, like `byte[3]` or `word[15]`.

The NES comes with 2K of system RAM (`0x000 .. 0x7FF`). Variables placed in the zeropage (addresses `0x00 .. 0xFF`) use smaller instructions to access them which give improved access times (these instructions are automatically selected when available to nel), and should be designated carefully. Temporary pointers should especially be located in the zero page, so that the indexing indirect and indirect indexing memory modes can be used.

Some cartridge mappers allow additional on-cart RAM outside of `0x000 .. 0x7FF`, for extra computation space. This might even be battery-backed, for saves. This depends largely on [[The Header Directive]] settings, although nel has no way to  verify that it exists on the particular mapper or not, it just has [[Bank Definitions]] to go by.

Example
-------
Here are some variable definitions:

    bank ram : ram[2048]
    in ram, 0x000:
        var pointer : word
        var playerX, playerY : word
        var updateSprites : byte
    in ram, 0x200:
        var sprite_data : byte[256]

