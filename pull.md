[[The Language Reference]] - [[Instructions]] - [[pull]]

The command <code><em>this</em>: pull</code> Pulls the topmost entry off of the stack and into <em>this</em>.<br/>
If <em>this</em> is <code>a</code>, the accumulator takes the value off the stack, and the p-flags <code>zero</code> and <code>negative</code> are modified accordingly.<br/>
If <em>this</em> is <code>p</code>, the processor status flags are changed to the value pulled off the stack.
    
<table class='figure_table'>
<tr><th>Usage</th><th>Opcode, 6502 mnemonic</th></tr>
<tr><td><code>a: pull</code></td><td>0x68, <code class='mnemonic'>pla</code></td></tr>
<tr><td><code>p: pull</code></td><td>0x28, <code class='mnemonic'>plp</code></td></tr>
</table>

**See also:** [[push]]