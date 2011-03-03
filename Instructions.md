Instructions take the form <code><em>receiver</em>: <em>command</em>, <em>command</em>, <em>command</em>, ...</code>.

The receiver in the instruction statement acts on those commands in sequence, first-to-last. This is the basis of most executable statements in nel.

Some commands expect an argument, which are to appear directly after the command name. The commands that are available depend on the receiver selected. The kinds of argument which each command can take also changes with the receiver.

Below is the list of the command availability for each receiver.

* `a` - **The Accumulator** - [[get]], [[put]], [[add]], [[addc]], [[sub]], [[subc]], [[or]], [[and]], [[xor]], [[cmp]], [[bit]], [[push]], [[pull]], [[not]], [[neg]], [[shl]], [[shr]], [[rol]], [[ror]].
* `x` - **Index Register X** - [[get]], [[put]], [[cmp]], [[inc]], [[dec]].
* `y` - **Index Register Y** - [[get]], [[put]], [[cmp]], [[inc]], [[dec]].
* `s` - **Stack Pointer** - [[get]], [[put]].
* `p` - **Processor Status** - [[set]], [[unset]], [[push]], [[pull]].
* <code>M*</code> - **Memory Term** - [[get]], [[put]], [[inc]], [[dec]], [[shl]], [[shr]], [[rol]], [[ror]].

\*M is just a generalization for expressing the several kinds of memory addressing operands available on the 6502, without explicitly stating each one. You will see this used a few times.