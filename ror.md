[[The Language Reference]] - [[Instructions]] - [[ror]]

The command <code><em>this</em>: ror</code> rotates the contents of <em>this</em> right by one bit, making the leftmost bit (bit 7) equal to the <code>carry</code> flag, and then shifting the rightmost bit (bit 0) into the <code>carry</code> flag.
The <code>zero</code> and <code>negative</code> p-flags are modified accordingly.

<table>
<tr><th>Usage</th><th>Opcode, 6502 mnemonic</th></tr>
<tr><td><code>a: ror</code></td><td>0x6A, <code>ror</code></td></tr>
<tr><td><code>@direct: ror</code></td><td>0x6E, <code>ror</code></td></tr>
<tr><td><code>@direct[x]: ror</code></td><td>0x7E, <code>ror</code></td></tr>
<tr><td><code>@zp: ror</code></td><td>0x66, <code>ror</code></td></tr>
<tr><td><code>@zp[x]: ror</code></td><td>0x76, <code>ror</code></td></tr>
</table>

**See also:** [[shl]], [[shr]], [[rol]]