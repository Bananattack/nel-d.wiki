This page summarizes the registers and memory addressing modes available to the 6502. Not every instruction can perform every addressing mode.

Here are the registers:

* **The Accumulator** - `a` - Used for arithmetic operations and to get/put memory in advanced ways. 
* **Index Register** - `x` - Assists with indexing memory locations, indirection, and counting loops.
* **Index Register** - `y` - Assists with indexing memory locations, indirection, and counting loops.
* **Stack Pointer** - `s` - The stack pointer, used to determine the current position in the stack page `0x1FF` down to `0x100`.
* **Processor Status** - `p` - The processor status, which has [[flags|Processor Status Flags]] that affect conditional branching and arithmetic.

Instructions which involve memory in some way (as an argument, or as a receiver object in command statements) take an extra 1 or 2 bytes, depending. Using anything else (register-based/implicit destination instructions) requires only the 1 byte of space for their opcode.

Here are the addressing modes available to memory terms:

* **Immediate Value**
* **Direct Addressing**
* **Direct Indexing (by X)**
* **Direct Indexing (by Y)**
* **Zero Page Direct Addressing**
* **Zero Page Direct Indexing (by X)**
* **Zero Page Direct Indexing (by Y)**
* **Zero Page Indexing (by X) Indirect**
* **Zero Page Indirect Indexing (by Y)**


