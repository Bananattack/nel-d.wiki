[[The Language Reference]] - [[String Literals]]

String literals are pieces of ASCII-encoded text appearing between two quotation marks. These quotation marks can be either single-quote `'` or double-quote `"`. A string ends when the same quote type used to open the string is used again, closing it. For example, `"Hello world"`.

Strings may use escape sequences like `\n`, `\r`, `\f`, `\t`, `\\`, and `\0`.

How a string is interpreted depends entirely on how and where it's used. But if it's interpreted as sequence of bytes (like in [[Data Statements]]), it's worth knowing that no `\0` terminator is implicitly added to a string.