[[The Language Reference]] - [[Instructions]] - [[and]]

The command <code>a: and *src*</code> performs a bitwise AND of the accumulator with contents of source argument <em>src</em>. The <code>zero</code> and <code>negative</code> p-flags are modified accordingly.

<table>
<tr><th>Usage</th><th>Opcode, 6502 mnemonic</th></tr>
<tr><td><code>a: and #immediate</code><td>0x29, <code>and</code></td></tr>
<tr><td><code>a: and @direct</code><td>0x2D, <code>and</code></td></tr>
<tr><td><code>a: and @direct[x]</code><td>0x3D, <code>and</code></td></tr>
<tr><td><code>a: and @direct[y]</code><td>0x39, <code>and</code></td></tr>
<tr><td><code>a: and @zp</code><td>0x25, <code>and</code></td></tr>
<tr><td><code>a: and @zp[x]</code><td>0x35, <code>and</code></td></tr>
<tr><td><code>a: and @[zp[x]]</code><td>0x21, <code>and</code></td></tr>
<tr><td><code>a: and @[zp][y]</code><td>0x31, <code>and</code></td></tr>
</table>

**See also:** [[or]], [[xor]], [[not]], [[bit]]