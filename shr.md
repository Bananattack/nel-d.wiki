[[The Language Reference]] - [[Instructions]] - [[shr]]

The command <code><em>this</em>: shr</code> shifts the contents of <em>this</em> right by one bit, shifting the rightmost bit (bit 0) into the <code>carry</code> flag, and making the leftmost bit (bit 7) a zero.
This is effectively division by 2. The <code>zero</code> and <code>negative</code> p-flags are modified accordingly.

<table>
<tr><th>Usage</th><th>Opcode, 6502 mnemonic</th></tr>
<tr><td><code>a: shr</code></td><td>0x4A, <code>lsr</code></td></tr>
<tr><td><code>@direct: shr</code></td><td>0x4E, <code>lsr</code></td></tr>
<tr><td><code>@direct[x]: shr</code></td><td>0x5E, <code>lsr</code></td></tr>
<tr><td><code>@zp: shr</code></td><td>0x46, <code>lsr</code></td></tr>
<tr><td><code>@zp[x]: shr</code></td><td>0x56, <code>lsr</code></td></tr>
</table>

**See also:** [[shl]], [[rol]], [[ror]]
