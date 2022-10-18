# Assimp mesh Meta Reference

You may add additional, Spring-specific information to .dae, .lwo and
other assimp-supported files in this extra lua file. It's usually named
after the models extension and placed at the /objects folder, next to
it. For instance, for testobject.dae you'd use testobject.dae.lua.

Variables are organised as such:

## Source

The engine source code which reads this file is viewable here:

  -
# General Formatting

check [Lua Documentation](http://www.lua.org/docs.html).

# Data Types

# Notes

  - the script MUST return exactly one model-table (which may be named
    arbitrarily)
  - the tree must reference ONLY object names defined in the assimp file
  - a piece-table key may NOT be "name" or "offset" (these are reserved
    keywords)

# Sections

## modelfilename.lua

<code>

    model = {
        pieces = {
           ...
        },
        radius = 0,
        midpos = { 0, 0, 0 },
        tex1 = "",
        --tex2 = "",
        numpieces = 1,

        globalvertexoffset = true,
        localpieceoffset = true,
    }
    return model

</code>

##### meshname

name of your mesh...

## pieces

Specifies the hierarchy of objects <code>

    model = {
        pieces = {
            piecename = {
                offset = {0.0, 0.0, 0.0},
                anotherpiecename = {
                    offset = {0.0, 0.0, 0.0},
                    ...
                },
                ...
            },
        },
        ...
    }
    return model

</code>

[Category:3D Models](Category:3D_Models "wikilink")