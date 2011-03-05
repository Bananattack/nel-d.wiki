[[The Language Reference]] - [[Instructions]] - [[dec]]

The code <code><em>this</em>: dec</code> decrements (subtracts one from) the contents of <em>this</em>. The <code>zero</code> and <code>negative</code> p-flags are modified accordingly.

<table>
<tr><th>Usage</th><th>Opcode, 6502 mnemonic</th></tr>
<tr><td><code><em>x</em>: dec</code></td><td>0xCA, <code>dex</code></td></tr>
<tr><td><code><em>y</em>: dec</code></td><td>0x88, <code>dey</code></td></tr>
<tr><td><code><em>@direct</em>: dec</code></td><td>0xCE, <code>dec</code></td></tr>
<tr><td><code><em>@direct[x]</em>: dec</code></td><td>0xDE, <code>dec</code></td></tr>
<tr><td><code><em>@zp</em>: dec</code></td><td>0xC6, <code>dec</code></td></tr>
<tr><td><code><em>@zp[x]</em>: dec</code></td><td>0xD6, <code>dec</code></td></tr>
</table>

**See also:** [[inc]]