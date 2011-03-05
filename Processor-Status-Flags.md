[[The Language Reference]] - [[Processor Status Flags]]

The processor status flags are bits in the register <code>p</code>, some of which are used in the conditions of `goto location when condition` statements, or be arguments in `p: set flag` or `p: unset flag`, and possibly other things too. The status flags are sometimes referred to as **p-flags** in this manual.

Below is a short list of the flags, and the actions available to each:

* `carry` - Arithmetic operations use this as a carry, borrow, or a place to put the discarded bit in a shift/rotate operation, among other things. (Operations: `branch`, `set`, `unset`).
* `zero` - Indicates a calculated value of some operation is zero. (Operations: `branch`).
* `overflow` - Used to indicate the sign bit was flipped because an arithmetic operation exceeded `-128 .. 127`. (Operations: `branch`, `unset`).
* `negative` - A value calculated is negative (in two's complement). (Operations: `branch`).
* `decimal` - Used for binary coded decimals. The NES doesn't have BCD support, so you should always turn this off. (Operations: `set`, `unset`).
* `interrupt` - When this is set, it will disable IRQ interrupts. (Operations: `set`, `unset`).

Note
----
Other operations than those described above may also affect these flags, so you should read over the documentation carefully.