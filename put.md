The command <code>*this*: put *src*</code>, copies the contents of the <em>this</em> into the destination <em>dest</em>. If <em>destination</em> is a register, then the <code>zero</code> and <code>negative</code> flags in <code>p</code> are modified. Otherwise, no p-flags change.


* ***this*: put a** - Copies the value of *this* into the register `a`, where *this* is the register `x` (opcode `0x8A`, 6502 mnemonic `txa`), the register `y` (opcode `0x98`, 6502 mnemonic `tya`), or some memory term `M` (alias for `a: get M` -- see [[get]] for details).
* WIP
