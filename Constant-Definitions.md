[[The Language Reference]] - [[Constant Definitions]]

Constant definitions are used to bind a name to a constant expression. This can reduce on the amount of magic numbers appearing in code. These don't require any ROM space where they're defined, and instead are substituted into whatever expressions that use them. This is accomplished by `let name = expr`, where **name** is what to call this constant, and **expr** is the value to bind to it.

Example
-------
This is an example of some constant definitions:
    let ppu_ctrl = 0x2000
    let ppu_mask = 0x2001
    let ppu_stat = 0x2002

    let PLAYER_INITIAL_HP = 10

    def palette: begin
        let BACKGROUND = 0x0F
        byte:
            -- Tiles
            BACKGROUND, 0x10, 0x11, 0x30,
            BACKGROUND, 0x10, 0x11, 0x19,
            BACKGROUND, 0x0F, 0x0F, 0x0F,
            BACKGROUND, 0x0F, 0x0F, 0x0F,
            -- Sprites
            BACKGROUND, 0x0F, 0x17, 0x37,
            BACKGROUND, 0x0F, 0x11, 0x21,
            BACKGROUND, 0x0F, 0x05, 0x05,
            BACKGROUND, 0x0F, 0x05, 0x05
    end