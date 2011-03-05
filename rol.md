[[The Language Reference]] - [[Instructions]] - [[rol]]

The command <code><em>this</em>: rol</code> rotates the contents of <em>this</em> left by one bit, making the rightmost bit (bit 0) equal to the <code>carry</code> flag, and then shifting the leftmost bit (bit 7) into the <code>carry</code> flag.
The <code>zero</code> and <code>negative</code> p-flags are modified accordingly.

<table>
<tr><th>Usage</th><th>Opcode, 6502 mnemonic</th></tr>
<tr><td><code><em>a</em>: rol</code></td><td>0x2A, <code>rol</code></td></tr>
<tr><td><code><em>@direct</em>: rol</code></td><td>0x2E, <code>rol</code></td></tr>
<tr><td><code><em>@direct[x]</em>: rol</code></td><td>0x3E, <code>rol</code></td></tr>
<tr><td><code><em>@zp</em>: rol</code></td><td>0x26, <code>rol</code></td></tr>
<tr><td><code><em>@zp[x]</em>: rol</code></td><td>0x36, <code>rol</code></td></tr>
</table>