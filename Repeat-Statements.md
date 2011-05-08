[[The Language Reference]] - [[Repeat Statements]]

Repeat statements provide a convenient way to generate to write loops that execute once, and then repeat as long their condition is still false. They have the form <code>repeat <em>...statements</em> until <em>condition</em></code>, where <b>statements</b> consist of the code to execute one or more times as long as the condition is false, and <b>condition</b> is a condition argument, similar to one that could be passed to `[[goto ... when |Branches]]`.

    x: get #30
    repeat
        x: dec
    until zero

    // This code is equivalent to the above, except that the labels are completely private in the former.
    x: get #30
    begin
        def loop:
        begin
            x: dec
        end
        goto loop when not zero
    end

Unconditional Repetiton
-----------------------

If you wish to repeat a loop unconditionally, you can use the form <code>repeat <em>...statements</em> end</code>, where <strong>statements</strong> are the code to repeat unconditionally. You can still break out of the loop by other means, such as a goto statement.

    repeat
        call player.move
    end

    // Equivalent to the above, but with private label, except that the labels are completely private in the former.
    begin
        def loop:
        begin
            call player.move
        end
        goto loop
    end