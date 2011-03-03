To include a binary file, such that it is embedded directly into your ROM, use the `embed 'filename'` statement, where *filename* is a [[string|String Literals]] naming what file to load. The contents of this binary are inserted verbatim.

Example
-------
This is an example of binary embedding:
    def monster_sprite:
        embed 'monster.chr'