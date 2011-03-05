[[The Language Reference]] - [[Instructions]] - [[addc]]

The command <code>a: addc *src*</code> adds the contents of source argument <em>src</em> into the accumulator, propogating the <code>carry</code> flag of <code>p</code> into the calculation.
The <code>zero</code> and <code>negative</code> p-flags are modified accordingly.
<code>overflow</code> is set if the two's complement value is outside of representable range (<code>a</code> + <em>src</em> is outside -128..127).
<code>carry</code> is set if <code>a</code> + <em>src</em> would need to carry a bit and overflowed (useful for multi-byte additions).

<table>
<tr><th>Usage</th><th>Opcode, 6502 mnemonic</th></tr>
<tr><td><code>a: addc #immediate</code></td><td>0x69, <code>adc</code></td></tr>
<tr><td><code>a: addc @direct</code></td><td>0x6D, <code>adc</code></td></tr>
<tr><td><code>a: addc @direct[x]</code></td><td>0x7D, <code>adc</code></td></tr>
<tr><td><code>a: addc @direct[y]</code></td><td>0x79, <code>adc</code></td></tr>
<tr><td><code>a: addc @zp</code></td><td>0x65, <code>adc</code></td></tr>
<tr><td><code>a: addc @zp[x]</code></td><td>0x75, <code>adc</code></td></tr>
<tr><td><code>a: addc @[zp[x]]</code></td><td>0x61, <code>adc</code></td></tr>
<tr><td><code>a: addc @[zp][y]</code></td><td>0x71, <code>adc</code></td></tr>
</table>

See [[add]] for a useful shorthand for addition without a `carry`.

**See also:** [[add]], [[sub]], [[subc]]