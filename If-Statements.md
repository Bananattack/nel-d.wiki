[[The Language Reference]] - [[If Statements]]

Sometimes it's handy to be able to toggle compilation of code based on some constant expression, or to conveniently branch on some conditional flag, without having to create all the labels yourself. An `if` statement in nel provides both of these things.

The syntax of a simple if statement takes the form <code>if <em>condition</em> then <em>...statements</em> end</code>, where <strong>condition</strong> is a condition to check, and <strong>statements</strong> are what to run when this condition is true. If the condition is a [[constant expression|Constant Expressions]], it is used to toggle the compilation of certain subsections of code, and the statements will only be inserted into the final code if the expression is nonzero. Alternatively, the condition can be a [[conditional flag|Processor Status Flags]], possibly negated by a `not` keyword (like `[[goto ... when ...|Branches]]` statements).

WIP