[[The Language Reference]] - [[The Header Directive]]

The header directive defines an iNES header, which describes what sort of cartridge ROM to generate. This is done by declaring a header with the `ines` keyword. It should appear before any other statements.

The directive's general form is structured like so:
    ines:
        setting = value,
        setting = value,
        ...
        setting = value

Header Settings
---------------
* `mapper` - Required. The memory mapper number, according to the iNES specification.
* `prg` - Required. The number of 16K PRG ROM banks in this cart.
* `chr` - Required. The number of 8K CHR ROM banks in this cart.
* `mirroring` - Optional. Nametable "mirroring" setting, where 0 is horizontal, and 1 is vertical. Defaults to 0.
* `battery` - Optional. Whether or not this cartridge has battery-backed RAM. Defaults to 0.
* `fourscreen` - Optional. Whether or not this cartridge has extra hardware for four nametables. Defaults to 0.

Example
-------
Here is one example of an possible header directive:

    ines:
        mapper = 4, // MMC3
        prg = 32, // 32 x 16K PRG ROM chunks
        chr = 32, // 32 x 8K CHR ROM chunks
        mirroring = 0 // Horizontally mirrored.
        battery = 1 // Has save RAM.