[[The Language Reference]] - [[Instructions]] - [[put]]

The command <code>*this*: put *src*</code>, copies the contents of the <em>this</em> into the destination <em>dest</em>. If <em>destination</em> is a register, then the <code>zero</code> and <code>negative</code> flags in <code>p</code> are modified. Otherwise, no p-flags change.

<table>
<tr><th>Usage</th><th>Compatible Receiver (and Opcode, 6502 mnemonic)</th></tr>
<tr><td><code><em>this</em>: put a</code></td><td><code>x</code> (0x8A, <code>txa</code>), <code>y</code> (0x98, <code>tya</code>), <code><em>M</em></code>*</td></tr>
<tr><td><code><em>this</em>: put x</code></td><td><code>a</code> (0xAA, <code>tax</code>), <code>s</code> (0xBA, <code>tsx</code>), <code><em>M</em></code>*</td></tr>
<tr><td><code><em>this</em>: put y</code></td><td><code>a</code> (0xA8, <code>tay</code>), <code><em>M</em></code>*</td></tr>
<tr><td><code><em>this</em>: put s</code></td><td><code>x</code> (0x9A, <code>txs</code>)</td></tr>
<tr><td><code><em>this</em>: put @direct</code></td><td><code>a</code> (0x8D, <code>sta</code>), <code>x</code> (0x8E, <code>stx</code>), <code>y</code> (0x8C, <code>sty</code>)</td></tr>
<tr><td><code><em>this</em>: put @direct[x]</code></td><td><code>a</code> (0x9D, <code>sta</code>)</td></tr>
<tr><td><code><em>this</em>: put @direct[y]</code></td><td><code>a</code> (0x99, <code>sta</code>)</td></tr>
<tr><td><code><em>this</em>: put @zp</code></td><td><code>a</code> (0x85, <code>sta</code>), <code>x</code> (0x86, <code>stx</code>), <code>y</code> (0x84, <code>sty</code>)</td></tr>
<tr><td><code><em>this</em>: put @zp[x]</code></td><td><code>a</code> (0x95, <code>sta</code>), <code>y</code> (0x94, <code>sty</code>)</td></tr>
<tr><td><code><em>this</em>: put @zp[y]</code></td><td><code>x</code> (0x96, <code>stx</code>)</td></tr>
<tr><td><code><em>this</em>: put @[zp[x]]</code></td><td><code>a</code> (0x81, <code>sta</code>)</td></tr>
<tr><td><code><em>this</em>: put @[zp][y]</code></td><td><code>a</code> (0x91, <code>sta</code>)</td></tr>
</table>
<br>
\* The code <code><em>M</em>: put <em>register</em></code> is just an alias for <code><em>register</em>: get <em>M</em></code>, and as a result, the <code>zero</code> and <code>negative</code> p-flags will be modified. The documentation for [[get]] should be consulted for further info.

**See also:** [[get]]