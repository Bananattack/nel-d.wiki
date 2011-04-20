[[The Language Reference]] - [[Data Statements]]

Data statements are used to write values into the ROM. They have the form `storage: item, item, ... item`, where **storage** is either `byte` (1 byte) or `word` (2 byte), and each **item** is a value to write. The items are padded with zeroes to the storage unit's size.

Items can be [[constant expressions|Constant Expressions]], with each value fitting into one storage unit. A `byte` can allow the unsigned integer values `0..255`, and a `word` can permit the values `0..65535`

Items can also be [[string literals|String Literals]]. Strings are treated as a sequence of ASCII characters, and they are *not* null-terminated. You should decide on whether you want length or a `\0` terminator of your own free will. Each character in the string is padded as necessary, depending on whether `byte` or `word` is used for a storage unit.

Example
-------
Here are some examples of data statements:

    def message:
        byte: "Hello World!\0"
    def powers_of_three:
        word: 1, 3, 9, 27, 81, 243, 729, 2187
    def jump_table:
        word: some_label - 1, another_label - 1
    
Note
----
It is important to know that the CPU has no way of telling which values are code and which are data, and if the Program Counter ends up on a data segment, it will execute that data as code. This can be used to your advantage, possibly, but you should be be aware of this fact, and be careful.