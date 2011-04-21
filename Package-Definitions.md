[[The Language Reference]] - [[Package Definitions]]

Packages are named [[scopes|Scoping]]. Basically, they allow grouping of a bunch of symbols into a common bundle. This is useful for keeping code modularly grouped, and reducing name collisions between same-named things, without having to prefix each item where they are declared. They are declared with the syntax `package name`, where **name** is what to call the package, and closed with `end`.


All definitions inside the package scope are binded to members of that package. Inside the package scope, they work similar to [[anonymous scopes|Scoping]]. Packages they also provide their members to outside code, through qualified names. Members can be referenced by their direct parents, by *prefixing* the a member with the package **name** and a `.`. For example `x` defined in an package `A`, can be referred to by `A.x` directly outside of `A`. Packages can be nested, or even declared local to an anonymous scope.

Packages extend previous package definitions of the same name in the same scope, so a package can be split across multiple files, if desired, and symbols are shared.

Example
-------
Declaring a package:

    package ppu
        package oam
            let address = 0x2003
            let data = 0x2004
            let dma = 0x4014
        end

        let ctrl = 0x2000
        let mask = 0x2001
        let status = 0x2002
        // oam stuff in separate package.
        let scroll = 0x2005
        let address = 0x2006
        let data = 0x2007
    end

An example of a code snippet, using the above package:

    def reset: begin
        p: unset decimal, set interrupt
        x: get #0xff, put s, inc, put @ppu.ctrl, put @ppu.mask
        begin def wait_for_vbl:
            a: bit @ppu.status
            goto wait_for_vbl when not negative
        end
        begin def wait_for_vbl:
            a: bit @ppu.status
            goto wait_for_vbl when not negative
        end
        def loop:
            goto loop
    end