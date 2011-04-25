[[The Language Reference]] - [[Enumeration Definitions]]

Sometimes it is desirable to declare several [[constants|Constant Definitions]] in sequential order, or just several related constants at once, and it becomes cumbersome to use the `let` statement. Sometimes we don't even want to care about the exact sequential values, aside from being unique from every other value in the sequence. These use cases are where the `enum` keyword can come in handy.

By writing `enum: name, name, name`, you can define several constants at once, where **name** is what to call each constant.