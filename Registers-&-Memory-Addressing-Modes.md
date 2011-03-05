[[The Language Reference]] - [[Registers & Memory Addressing Modes]]

This page summarizes the registers and memory addressing modes available to the 6502.

Registers
---------
The 6502 has a limited set of registers to work with, with each register serving its own important purpose:

* `a` - **The Accumulator** - Used for arithmetic operations and to get/put memory in advanced ways. 
* `x` - **Index Register X** - Assists with indexing memory locations, indirection, and counting loops.
* `y` - **Index Register Y** - Assists with indexing memory locations, indirection, and counting loops.
* `s` - **Stack Pointer** - The stack pointer, used to determine the current position in the stack page `0x1FF` down to `0x100`.
* `p` - **Processor Status** - The processor status, which has [[flags|Processor Status Flags]] that affect conditional branching and arithmetic.

Memory Addressing
-----------------
Instructions which involve memory in some way (as an argument, or as a receiver object in command statements) take an extra 1 or 2 bytes, depending. Using anything else (register-based/implicit destination instructions) requires only the 1 byte of space for their opcode.

Here are the addressing modes available to memory terms. Not every instruction can perform every addressing mode.

* `#expr` - **Immediate Value** - An immediate value between 0 and 255. 1 byte for term.
* `@expr` - **Direct Addressing** - Direct memory addressing of a 16-bit location. 1 or 2 bytes for term, depending on if the address expression is less than 256.
* `@expr[x]` - **Direct Indexing (by X)** - Direct memory index of a 16-bit location, by the register X. 1 or 2 bytes for term, depending on if the address expression is less than 256. 
* `@expr[y]` - **Direct Indexing (by Y)** - Direct memory index of a 16-bit location, by the register Y. 1 or 2 bytes for term, depending on if the address expression is less than 256.
* `@[expr[x]]` - **Indexing (by X) Indirect** - Indirectly addresses a value retreived by indexing the zero page. 1 byte for term.
* `@[expr][y]` - **Indirect Indexing (by Y)** - Indexes a location that is indirectly addressesed by a value in the zero page. 1 byte for term.

Zero Page and Absolute
----------------------
If an address in the range `0..255`, it is said to be a **zero page** address. If an address is outside the zero page, it is said to be **absolute**.