[[The Language Reference]] - [[Instructions]] - [[get]]

The command <code>*this*: get *src*</code> copies the contents of source argument <em>src</em> into <em>this</em>. The <code>zero</code> and <code>negative</code> p-flags are modified accordingly.

<table>
<tr><th>Usage</th><th>Compatible Receiver (and Opcode, 6502 mnemonic)</th></tr>
<tr><td><code><em>this</em>: get a</code></td><td><code>x</code> (0xAA, <code class='mnemonic'>tax</code>), <code>y</code> (0xA8, <code class='mnemonic'>tay</code>), <code><em>M</em></code>*</td></tr>
<tr><td><code><em>this</em>: get x</code></td><td><code>a</code> (0x8A, <code class='mnemonic'>txa</code>), <code>s</code> (0x9A, <code class='mnemonic'>txs</code>), <code><em>M</em></code>*</td></tr>
<tr><td><code><em>this</em>: get y</code></td><td><code>a</code> (0x98, <code class='mnemonic'>tya</code>), <code><em>M</em></code>*</td></tr>
<tr><td><code><em>this</em>: get s</code></td><td><code>x</code> (0xBA, <code class='mnemonic'>tsx</code>)</td></tr>
<tr><td><code><em>this</em>: get #immediate</code></td><td><code>a</code> (0xA9, <code class='mnemonic'>lda</code>), <code>x</code> (0xA2, <code class='mnemonic'>ldx</code>), <code>y</code> (0xA0, <code class='mnemonic'>ldy</code>)</td></tr>
<tr><td><code><em>this</em>: get @direct</code></td><td><code>a</code> (0xAD, <code class='mnemonic'>lda</code>), <code>x</code> (0xAE, <code class='mnemonic'>ldx</code>), <code>y</code> (0xAC, <code class='mnemonic'>ldy</code>)</td></tr>
<tr><td><code><em>this</em>: get @direct[x]</code></td><td><code>a</code> (0xBD, <code class='mnemonic'>lda</code>), <code>y</code> (0xBC, <code class='mnemonic'>ldy</code>)</td></tr>
<tr><td><code><em>this</em>: get @direct[y]</code></td><td><code>a</code> (0xB9, <code class='mnemonic'>lda</code>), <code>x</code> (0xBE, <code class='mnemonic'>ldx</code>)</td></tr>
<tr><td><code><em>this</em>: get @zp</code></td><td><code>a</code> (0xA5, <code class='mnemonic'>lda</code>), <code>x</code> (0xA6, <code class='mnemonic'>ldx</code>), <code>y</code> (0xA4, <code class='mnemonic'>ldy</code>)</td></tr>
<tr><td><code><em>this</em>: get @zp[x]</code></td><td><code>a</code> (0xB5,<code class='mnemonic'>lda</code>), <code>y</code> (0xB4, <code class='mnemonic'>ldy</code>)</td></tr>
<tr><td><code><em>this</em>: get @zp[y]</code></td><td><code>x</code> (0xB6, <code class='mnemonic'>ldx</code>)</td></tr>
<tr><td><code><em>this</em>: get @[zp[x]]</code></td><td><code>a</code> (0xA1, <code class='mnemonic'>lda</code>)</td></tr>
<tr><td><code><em>this</em>: get @[zp][y]</code></td><td><code>a</code> (0xB1, <code class='mnemonic'>lda</code>)</td></tr>
</table>

\* The code <code><em>M</em>: get <em>register</em></code> is just an alias for <code><em>register</em>: put <em>M</em></code>, and as a result no p-flags are affected by getting a <code><em>register</em></code> into <code><em>M</em></code>. The documentation for [[put]] should be consulted for further info.

**See also:** [[put]]