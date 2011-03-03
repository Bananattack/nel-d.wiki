The command <code>*this*: put *src*</code>, copies the contents of the <em>this</em> into the destination <em>dest</em>. If <em>destination</em> is a register, then the <code>zero</code> and <code>negative</code> flags in <code>p</code> are modified. Otherwise, no p-flags change.


* ***this*: put a** - Copies the value of *this* into the register `a`, where *this* is the register `x` (opcode `0x8A`, 6502 mnemonic `txa`), the register `y` (opcode `0x98`, 6502 mnemonic `tya`), or some memory term `M` (alias for `a: get M` -- see [[get]] for details).
* ***this*: put x** - Copies the value of *this* into the register `x`, where *this* is the register `a` (opcode `0xAA`, 6502 mnemonic `tax`), the register `s` (opcode `0xBA`, 6502 mnemonic `tsx`), or some memory term `M` (alias for `x: get M` -- see [[get]] for details).
* ***this*: put y** - Copies the value of *this* into the register `x`, where *this* is the register `a` (opcode `0xA8`, 6502 mnemonic `tay`), or some memory term `M` (alias for `x: get M` -- see [[get]] for details).
* more