[[The Language Reference]] - [[Instructions]] - [[dec]]

The code <code><em>this</em>: dec</code> decrements (subtracts one from) the contents of <em>this</em>. The <code>zero</code> and <code>negative</code> p-flags are modified accordingly.

<table>
<tr><th>Usage</th><th>Opcode, 6502 mnemonic</th></tr>
<tr><td><code><em>x</em>: dec</code></td><td>0xCA, <code class='mnemonic'>dex</code></td></tr>
<tr><td><code><em>y</em>: dec</code></td><td>0x88, <code class='mnemonic'>dey</code></td></tr>
<tr><td><code><em>@direct</em>: dec</code></td><td>0xCE, <code class='mnemonic'>dec</code></td></tr>
<tr><td><code><em>@direct[x]</em>: dec</code></td><td>0xDE, <code class='mnemonic'>dec</code></td></tr>
<tr><td><code><em>@zp</em>: dec</code></td><td>0xC6, <code class='mnemonic'>dec</code></td></tr>
<tr><td><code><em>@zp[x]</em>: dec</code></td><td>0xD6, <code class='mnemonic'>dec</code></td></tr>
</table>