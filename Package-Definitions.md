Packages are named [[scopes|Scoping]]. Basically, they allow grouping of a bunch of symbols into a common bundle. This is useful for keeping code modularly grouped, and reducing name collisions between same-named things, without having to prefix each item where they are declared. They are declared with the syntax `package name`, where **name** is what to call the package, and closed with `end`.


All definitions inside the package scope are binded to members of that package. Inside the package scope, they work similar to [[anonymous scopes|Scoping]]. Packages they also provide their members to outside code, through qualified names. Members can be referenced by their direct parents, by *prefixing* the a member with the package **name** and a `.`. For example `x` defined in an package `A`, can be referred to by `A.x` directly outside of `A`. Packages can be nested, or even declared in an anonymous scope (why you'd do that, who knows, but it's allowed).

Packages extend previous package definitions of the same name in the same scope, so a package can be split across multiple files, if desired, and symbols are shared.

TODO EXAMPLES