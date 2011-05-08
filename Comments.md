[[The Language Reference]] - [[Comments]]

Comments are a means for the user to indicate to the compiler that a particular portion of text should be skipped over and not parsed. This can be useful for documentation, especially in low-level programming. It can also be handy for debugging, to comment out a section of code in order to narrow down a bug.

Comments come in two flavors. Both are ripped straight from C++. After all, why change what works?

First, there is the single-line `//` comment, which ignores all text after the `//` until the next line.

    // This is a single-line comment

Next, there is the `/* ... */` comment, which ignores all text between the opening `/*` and the closing `*/`, and may span multiple lines.

    /*
     A slash-star comment may span multiple lines
     As you can observe.
     */
    var foo /*: byte*/ : word

You can also use conditional compilation with [[if statements]] as a means of disabling some code, which will exclude the code if the condition evaluates to zero. But this has the caveat of requiring syntactically valid code inside the brackets, but can be another useful tool.

    if 0 then
        a: get @unicorn
    end