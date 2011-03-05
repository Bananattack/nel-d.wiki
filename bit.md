[[The Language Reference]] - [[Instructions]] - [[bit]]

The command <code>a: bit *src*</code> performs a bitwise test of the accumulator with contents of source argument <em>src</em>.
The accumulator is unaffected, and certain p-flags are modified instead.
The <code>overflow</code> is bit 6 of <em>src</em>, <code>carry</code> bit 7 of <em>src</em>, and <code>zero</code> is modified reflecting whether or not the expression <code>a</code> &amp; <em>src</em> is zero.

<table>
<tr><th>Usage</th><th>Opcode, 6502 mnemonic</th></tr>
<tr><td><code>a: bit @direct</code><td>0x24, <code>bit</code></td></tr>
<tr><td><code>a: bit @zp</code><td>0x2C, <code>bit</code></td></tr>
</table>


**See also:** [[and]], [[cmp]]
