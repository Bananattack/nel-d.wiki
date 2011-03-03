The command <code>*this*: get *src*</code>, copies the contents of source argument <em>src</em> into <em>this</em>. The <code>zero</code> and <code>negative</code> p-flags are modified accordingly.

*this*: get a
-------------
* Copies the value of the register `a` into *this*, where *this* is the register `x` (opcode `0xAA`, 6502 mnemonic `tax`), the register `y` (opcode `0xA8`, 6502 mnemonic `tay`), or some memory term `M` (alias for `a: put M` -- see [[put]] for details).

*this*: get x
-------------
* Copies the value of the register `x` into *this*, where *this* is the register `a` (opcode `0x8A`, 6502 mnemonic `txa`), the register `s` (opcode `0x9A`, 6502 mnemonic `txs`), or some memory term `M` (alias for `x: put M` -- see [[put]] for details).

*this*: get y
-------------
* Copies the value of the register `y` into *this*, where *this* is the register `a` (opcode `0x98`, 6502 mnemonic `tya`), or some memory term `M` (alias for `y: put M` -- see [[put]] for details).

x: get s
-------------
* Copies the value of the register `s` into the register `x` (opcode `0xBA`, 6502 mnemonic `tsx`).

*this*: get #*immediate*
----------------------
* Copies the *immediate* value, into *this*, where *this* is the register `a` (opcode `0xA9`, 6502 mnemonic `lda`), the register `x` (opcode `0xA2`, 6502 mnemonic `ldx`), or the register `y` (opcode `0xA0`, 6502 mnemonic `ldy`)

*this*: get @*addr*
-------------------
* Copies a value existing at the memory address *addr*, into *this*, where *this* is the register `a` (zero-page opcode `0xA5`, absolute opcode `0xAD`, 6502 mnemonic `lda`), the register `x` (zero-page opcode `0xA6`, absolute opcode `0xAE`, 6502 mnemonic `ldx`), or the register `y` (zero-page opcode `0xA4`, absolute opcode `0xAC`, 6502 mnemonic `ldy`).

*this*: get @*addr*[x]
-------------------
* Copies a value existing at the memory address *addr*, indexed by `x`, into *this*, where *this* is the register `a` (zero-page opcode `0xB5`, absolute opcode `0xBD`, 6502 mnemonic `lda`), or the register `y` (zero-page opcode `0xB4`, absolute opcode `0xBC`, 6502 mnemonic `ldy`).

*this*: get @*addr*[y]
-------------------
* Copies a value existing at the memory address *addr*, indexed by `y`, into *this*, where *this* is the register `x` (zero-page opcode `0xB9`, 6502 mnemonic `lda`), or the register `x` (zero-page opcode `0xB6`, absolute opcode `0xBE`, 6502 mnemonic `ldx`).

a: get @[*addr*[x]]
-------------------
* Copies a value existing at the memory address *addr* indexed by `x` and then indirected, into the register `a` (opcode `0xB1`, 6502 mnemonic `lda`).

a: get @[*addr*][y]
-------------------
* Copies a value existing at the memory address *addr* indirected and then indexed by `y`, into the register `a` (opcode `0xB1`, 6502 mnemonic `lda`).
