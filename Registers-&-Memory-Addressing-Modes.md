This page summarizes the registers and memory addressing modes available to the 6502.

The 6502 has a limited set of registers to work with, with each register serving its own important purpose:

* <u>The Accumulator</u> - `a` - Used for arithmetic operations and to get/put memory in advanced ways. 
* <u>Index Register</u> - `x` - Assists with indexing memory locations, indirection, and counting loops.
* <u>Index Register</u> - `y` - Assists with indexing memory locations, indirection, and counting loops.
* <u>Stack Pointer</u> - `s` - The stack pointer, used to determine the current position in the stack page `0x1FF` down to `0x100`.
* <u>Processor Status</u> - `p` - The processor status, which has [[flags|Processor Status Flags]] that affect conditional branching and arithmetic.

Instructions which involve memory in some way (as an argument, or as a receiver object in command statements) take an extra 1 or 2 bytes, depending. Using anything else (register-based/implicit destination instructions) requires only the 1 byte of space for their opcode.

Here are the addressing modes available to memory terms. Not every instruction can perform every addressing mode.

* <u>Immediate Value</u> - `#expr` - An immediate value between 0 and 255. 1 byte for term.
* <u>Direct Addressing</u> - `@expr` - Direct memory addressing of a 16-bit location. 2 bytes for term.
* <u>Direct Indexing (by X)</u> - `@expr[x]` - Direct memory index of a 16-bit location, by the register X. 2 bytes for term.
* <u>Direct Indexing (by Y)</u> - `@expr[y]` - Direct memory index of a 16-bit location, by the register Y. 2 bytes for term.
* <u>Zero Page Direct Addressing</u> - `@expr` - Direct memory addressing of an 8-bit location on the zero page. 1 byte for term.
* <u>Zero Page Direct Indexing (by X)</u> - `@expr[x]` - Direct memory addressing of an 8-bit location on the zero page. 1 byte for term.
* <u>Zero Page Direct Indexing (by Y)</u> - `@expr[y]` - Direct memory addressing of an 8-bit location on the zero page. 1 byte for term.
* <u>Zero Page Indexing (by X) Indirect</u> - `@[expr[x]]` - Indirectly addresses a value retreived by indexing the zero page. 1 byte for term.
* <u>Zero Page Indirect Indexing (by Y)</u> - `@[expr][y]` - Indexes a location that is indirectly addressesed by a value in the zero page. 1 byte for term.


