[[The Language Reference]] - [[Instructions]] - [[or]]

The code <code>a: or *src*</code> performs a bitwise OR of the accumulator with contents of source argument <em>src</em>. The <code>zero</code> and <code>negative</code> p-flags are modified accordingly.
<table>
<tr><th>Usage</th><th>Opcode, 6502 mnemonic</th></tr>
<tr><td><code>a: or #immediate</code></td><td>0x09, <code>ora</code></td></tr>
<tr><td><code>a: or @direct</code></td><td>0x0D, <code>ora</code></td></tr>
<tr><td><code>a: or @direct[x]</code></td><td>0x1D, <code>ora</code></td></tr>
<tr><td><code>a: or @direct[y]</code></td><td>0x19, <code>ora</code></td></tr>
<tr><td><code>a: or @zp</code></td><td>0x05, <code>ora</code></td></tr>
<tr><td><code>a: or @zp[x]</code></td><td>0x15, <code>ora</code></td></tr>
<tr><td><code>a: or @[zp[x]]</code></td><td>0x01, <code>ora</code></td></tr>
<tr><td><code>a: or @[zp][y]</code></td><td>0x11, <code>ora</code></td></tr>
</table>

**See also:** [[and]], [[xor]], [[not]]