[[The Language Reference]] - [[Binary Embeds]]

Sometimes, when you have certain kinds of resources, such as image data, it can be useful to insert it in binary form rather than typing out each byte using [[Data Statements]]. To include a binary file, such that it is embedded directly into your ROM, use the `embed 'filename'` statement, where **filename** is a [[string|String Literals]] naming what file to load. The contents of this binary are inserted verbatim.

Example
-------
This is an example of binary embedding:

    def monster_sprite:
        embed 'monster.chr'