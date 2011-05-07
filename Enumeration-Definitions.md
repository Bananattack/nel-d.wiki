[[The Language Reference]] - [[Enumeration Definitions]]

Sometimes it is desirable to declare several [[constants|Constant Definitions]] in sequential order, or just several related constants at once, and it becomes cumbersome to use the `let` statement. Sometimes we don't even want to care about the exact sequential values, aside from being auto-incrementing. These use cases are where the `enum` keyword can come in handy, which defines a set of enumerated constants.

By writing `enum: name, name, name`, you can define several constants at once, where **name** is what to call each constant. The first constant is given the value 0, the next constant is given the value 1, the one after that is given the value 2, and so on.

You can also optionally specify exact values to some of the constants defined by an `enum` statement, like `enum: name = expr, name, name`, where **expr** is a value to assign the constant, and every constant declared without a value takes its previous constant's value and increments it by 1.

The enum definition can optionally include a **size**, of either `byte` or `word`, to constraint the values each enumerated constant can take on, as in the form `enum: size: name, name, name`. It defaults to `word` if omitted. If a constant is declared as `word`-sized but evaluates within the range `0..255`, nel is still smart enough to take advantage of this when it matters.

Example
-------
This is an example of some enum definitions:

    enum: byte:
        TYPE_NONE,
        TYPE_PLAYER,
        TYPE_COIN,
        TYPE_LASER,
        TYPE_GREMLIN = 100,
        TYPE_SLIME,
        TYPE_GHOUL

    enum:
        ATTRIBUTE_PAL_0,
        ATTRIBUTE_PAL_1,
        ATTRIBUTE_PAL_2,
        ATTRIBUTE_PAL_3,
        // 0x04, 0x8, 0x10 are unused
        ATTRIBUTE_BEHIND = 0x20,
        ATTRIBUTE_HFLIP = 0x40,
        ATTRIBUTE_VFLIP = 0x80
