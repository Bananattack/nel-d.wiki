[[The Language Reference]] - [[Instructions]] - [[shl]]

The command <code><em>this</em>: shl</code> shifts the contents of <em>this</em> left by one bit, shifting the leftmost bit (bit 7) into the <code>carry</code> flag, and making the rightmost bit (bit 0) a zero.
This is effectively multiplication by 2. The <code>zero</code> and <code>negative</code> p-flags are modified accordingly.

<table>
<tr><th>Usage</th><th>Opcode, 6502 mnemonic</th></tr>
<tr><td><code><em>a</em>: shl</code></td><td>0x0A, <code>asl</code></td></tr>
<tr><td><code><em>@direct</em>: shl</code></td><td>0x0E, <code>asl</code></td></tr>
<tr><td><code><em>@direct[x]</em>: shl</code></td><td>0x1E, <code>asl</code></td></tr>
<tr><td><code><em>@zp</em>: shl</code></td><td>0x06, <code>asl</code></td></tr>
<tr><td><code><em>@zp[x]</em>: shl</code></td><td>0x16, <code>asl</code></td></tr>
</table>