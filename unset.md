[[The Language Reference]] - [[Instructions]] - [[unset]]

The command <code><em>this</em>: unset <em>flag</em></code> unsets (turns off) the processor status <em>flag</em> (sometimes referred to as a p-flag by the compiler and this documentation). This can affect the internal state of the processor.

<table>
<tr><th>Usage</th><th>Compatible Receiver (and Opcode)</th></tr>
<tr><td><code>p: unset carry</code></td><td>0x18, <code>clc</code></td></tr>
<tr><td><code>p: unset interrupt</code></td><td>0x58, <code>cli</code></td></tr>
<tr><td><code>p: unset decimal</code></td><td>0xD8, <code>cld</code></td></tr>
<tr><td><code>p: unset overflow</code></td><td>0xB8, <code>clv</code></td></tr>
</table>

**See also:** [[set]]