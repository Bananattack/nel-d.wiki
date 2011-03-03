The ability to hop around within the code is useful, and so is branching on a condition, or indirectly jumping to a location based on a pointer in memory. The `goto` statement can handle these things.

Unconditional Jump
------------------
To *directly* jump to a new position in the code, use the syntax `goto location`, where **location** is an unsigned 16-bit integer value between 0..65535. (Opcode `0x4C`, 6502 mnemonic `jmp`)

Indirect Jump
-------------
To *indirectly* jump to a new position in the code using a pointer to the location in memory, use the syntax `goto [location]`, where **location** is an unsigned 16-bit integer value between 0..65535. (Opcode `0x6C`, 6502 mnemonic `jmp`)

Addresses are stored in little-endian order. Note that the 6502 has a quirk if the **location**'s has the form `0x--FF`, which grabs `0x--FF` and `0x--00` instead of `0x--FF` and `(0x--FF + 1)` (The low byte wraps around).

Conditional Branching
---------------------
To *conditionally* jump to a new position in the code, depending on a conditional flag, then use the form `goto location when condition`, where **condition** is a [[status flag|Processor Status Flags]], **location** is an unsigned 16-bit integer value between 0..65535, and **location** is within an offset of `-128 .. 127` bytes from the current rom position. For instance, `goto foo when carry`.

The `condition` can be prefixed by `not` to negate the flag, and branch when this condition is unset, rather than set. For example, `goto loop when not zero`.

If you need to jump further than the machine-supported `-128 .. 127` bytes, then you should replace code that looks like this:
    goto foo when condition
    // ...
    def foo:
with something like this:
    goto skip when not condition
    goto foo
    def skip:
    //...
    def foo:

These are possible **conditions** for use with `goto location when condition`:

* `goto location when carry` (Opcode `0xB0`, 6502 mnemonic `bcs`) - To branch when carry flag is set.
* `goto location when not carry` (Opcode `0x90`, 6502 mnemonic `bcc`) - To branch when carry flag is unset.
* `goto location when zero` (Opcode `0xF0`, 6502 mnemonic `beq`) - To branch when zero flag is set.
* `goto location when not zero` (Opcode `0xD0`, 6502 mnemonic `bne`)  - To branch when zero flag is unset.
* `goto location when overflow` (Opcode `0x70`, 6502 mnemonic `bvs`) - To branch when overflow flag is set.
* `goto location when not overflow` (Opcode `0x50`, 6502 mnemonic `bvc`) - To branch when overflow is unset.
* `goto location when negative` (Opcode `0x30`, 6502 mnemonic `bmi`) - To branch when negative flag is set.
* `goto location when not negative` (Opcode `0x10`, 6502 mnemonic `bpl`) - To branch when negative flag is unset.