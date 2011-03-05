[[The Language Reference]] - [[Instructions]] - [[inc]]

The code <code><em>this</em>: inc</code> increments (adds one to) the contents of <em>this</em>. The <code>zero</code> and <code>negative</code> p-flags are modified accordingly.

<table>
<tr><th>Usage</th><th>Opcode, 6502 mnemonic</th></tr>
<tr><td><code>x: inc</code></td><td>0xE8, <code>inx</code></td></tr>
<tr><td><code>y: inc</code></td><td>0xC8, <code>iny</code></td></tr>
<tr><td><code>@direct: inc</code></td><td>0xEE, <code>inc</code></td></tr>
<tr><td><code>@direct[x]: inc</code></td><td>0xFE, <code>inc</code></td></tr>
<tr><td><code>@zp: inc</code></td><td>0xE6, <code>inc</code></td></tr>
<tr><td><code>@zp[x]: inc</code></td><td>0xF6, <code>inc</code></td></tr>
</table>

**See also:** [[dec]]