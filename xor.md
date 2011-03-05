[[The Language Reference]] - [[Instructions]] - [[xor]]

The command <code>a: xor *src*</code> performs a bitwise XOR (exclusive OR) of the accumulator with contents of source argument <em>src</em>. The <code>zero</code> and <code>negative</code> p-flags are modified accordingly.

<table>
<tr><th>Usage</th><th>Opcode, 6502 mnemonic</th></tr>
<tr><td><code>a: xor #immediate</code><td>0x49, <code>xor</code></td></tr>
<tr><td><code>a: xor @direct</code><td>0x4D, <code>xor</code></td></tr>
<tr><td><code>a: xor @direct[x]</code><td>0x5D, <code>xor</code></td></tr>
<tr><td><code>a: xor @direct[y]</code><td>0x59, <code>xor</code></td></tr>
<tr><td><code>a: xor @zp</code><td>0x45, <code>xor</code></td></tr>
<tr><td><code>a: xor @zp[x]</code><td>0x55, <code>xor</code></td></tr>
<tr><td><code>a: xor @[zp[x]]</code><td>0x41, <code>xor</code></td></tr>
<tr><td><code>a: xor @[zp][y]</code><td>0x51, <code>xor</code></td></tr>
</table>

**See also:** [[or]], [[and]], [[not]]