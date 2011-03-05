[[The Language Reference]] - [[Instructions]] - [[cmp]]

Compares the contents of <em>this</em> to that of <em>src</em>. This is basically accomplished by a subtraction that does not affect <em>this</em>, but only some flags in <code>p</code>: <code>zero</code>, <code>negative</code>, and <code>carry</code>. Sets <code>zero</code> if <em>this</em> and <em>src</em> are equal, and unsets if they are not. Sets <code>negative</code> if <em>this</em> &gt;= <em>src</em> (signed), and unsets if <em>this</em> &lt; <em>src</em> (signed). Sets <code>carry</code> if <em>this</em> &gt;= <em>src</em> (unsigned), and unsets if <em>this</em> &lt; <em>src</em> (unsigned).
    
<table>
<tr><th>Usage</th><th>Compatible Receiver (and Opcode, 6502 mnemonic)</th></tr>
<tr><td><code><em>this</em>: cmp #immediate</code></td><td><code>a</code> (0xC9, <code class='mnemonic'>cmp</code>), <code>x</code> (0xE0, <code class='mnemonic'>cpx</code>), <code>y</code> (0xC0, <code class='mnemonic'>cpy</code>)</td></tr>
<tr><td><code><em>this</em>: cmp @direct</code></td><td><code>a</code> (0xCD, <code class='mnemonic'>cmp</code>), <code>x</code> (0xEC, <code class='mnemonic'>cpx</code>), <code>y</code> (0xCC, <code class='mnemonic'>cpy</code>)</td></tr>
<tr><td><code><em>this</em>: cmp @direct[x]</code></td><td><code>a</code> (0xDD, <code class='mnemonic'>cmp</code>)</td></tr>
<tr><td><code><em>this</em>: cmp @direct[y]</code></td><td><code>a</code> (0xD9, <code class='mnemonic'>cmp</code>)</td></tr>
<tr><td><code><em>this</em>: cmp @zp</code></td><td><code>a</code> (0xC5, <code class='mnemonic'>cmp</code>), <code>x</code> (0xE4, <code class='mnemonic'>cpx</code>), <code>y</code> (0xC4, <code class='mnemonic'>cpy</code>)</td></tr>
<tr><td><code><em>this</em>: cmp @zp[x]</code></td><td><code>a</code> (0xD5, <code class='mnemonic'>cmp</code>)</tr>
<tr><td><code><em>this</em>: cmp @[zp[x]]</code></td><td><code>a</code> (0xC1, <code class='mnemonic'>cmp</code>)</td></tr>
<tr><td><code><em>this</em>: cmp @[zp][y]</code></td><td><code>a</code> (0xD1, <code class='mnemonic'>cmp</code>)</td></tr>
</table>

**See also:** [[sub]], [[subc]], [[bit]]