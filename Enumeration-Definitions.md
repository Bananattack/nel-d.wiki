[[The Language Reference]] - [[Enumeration Definitions]]

Sometimes it is desirable to declare several [[constants|Constant Definitions]] in sequential order, or just several related constants at once, and it becomes cumbersome to use the `let` statement. Sometimes we don't even want to care about the exact sequential values, aside from being unique from every other value in the sequence. These use cases are where the `enum` keyword can come in handy.

By writing `enum: name, name, name`, you can define several constants at once, where **name** is what to call each constant. The first constant is given the value 0, the next constant is given the value 1, the one after that is given the value 2, and so on.

You can also optionally specify exact values to some of the constants defined by an `enum` statement, like `enum: name = expr, name, name`, where **expr** is a value to assign the constant, and every constant declared without a value takes its previous constant's value and increments it by 1.