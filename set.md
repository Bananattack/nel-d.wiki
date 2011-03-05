[[The Language Reference]] - [[Instructions]] - [[set]]

The command <code><em>this</em>: set <em>flag</em></code> sets (turns on) the processor status <em>flag</em> (sometimes referred to as a p-flag by the compiler and this documentation). This can affect the internal state of the processor.

<table>
<tr><th>Usage</th><th>Opcode, 6502 mnemonic</th></tr>
<tr><td><code>p: set carry</code></td><td>0x38, <code>sec</code></td></tr>
<tr><td><code>p: set interrupt</code></td><td>0x78, <code>sei</code></td></tr>
<tr><td><code>p: set decimal</code></td><td>0xF8, <code>sed</code></td></tr>
</table>

**See also:** [[unset]]