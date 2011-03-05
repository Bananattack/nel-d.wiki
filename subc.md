[[The Language Reference]] - [[Instructions]] - [[subc]]

The command <code>a: subc *src*</code> subtracts the contents of source argument <em>src</em> from the accumulator, using (1 - <code>carry</code>) as a borrow in the calculation. The <code>zero</code> and <code>negative</code> p-flags are modified accordingly. <code>overflow</code> is set if the two's complement value is outside of representable range (<code>a</code> - <em>src</em> is outside -128..127). <code>carry</code> is unset if <code>a</code> - <em>src</em> would need to borrow a bit and overflowed (useful for multi-byte subtracts).
    
<table>
<tr><th>Usage</th><th>Opcode, 6502 mnemonic</th></tr>
<tr><td><code>a: subc #immediate</code></td><td>0xE9, <code>sbc</code></td></tr>
<tr><td><code>a: subc @direct</code></td><td>0xED, <code>sbc</code></td></tr>
<tr><td><code>a: subc @direct[x]</code></td><td>0xFD, <code>sbc</code></td></tr>
<tr><td><code>a: subc @direct[y]</code></td><td>0xF9, <code>sbc</code></td></tr>
<tr><td><code>a: subc @zp</code></td><td>0xE5, <code>sbc</code></td></tr>
<tr><td><code>a: subc @zp[x]</code></td><td>0xF5, <code>sbc</code></td></tr>
<tr><td><code>a: subc @[zp[x]]</code></td><td>0xE1, <code>sbc</code></td></tr>
<tr><td><code>a: subc @[zp][y]</code></td><td>0xF1, <code>sbc</code></td></tr>
</table>

See [[sub]] for a useful shorthand for addition without a borrow (1 - `carry`).

**See also:** [[add]], [[sub]], [[addc]], [[cmp]]