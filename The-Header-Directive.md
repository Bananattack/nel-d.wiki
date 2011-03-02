The `ines` statement defines an iNES header, which describes what sort of cartridge ROM to generate. It should appear before any other statements.

Header Settings
---------------
* `mapper` - Required. The memory mapper number, according to the iNES specification.
* `prg` - Required. The number of 16K PRG ROM banks in this cart.
* `chr` - Required. The number of 8K CHR ROM banks in this cart.
* `mirroring` - Optional. Nametable "mirroring" setting, where 0 is horizontal, and 1 is vertical. Defaults to 0.
* `battery` - Optional. Whether or not this cartridge has battery-backed RAM. Defaults to 0.
* `fourscreen` - Optional. Whether or not this cartridge has extra hardware for four nametables. Defaults to 0.