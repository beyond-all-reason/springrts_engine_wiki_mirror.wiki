# .obj Mesh Meta Reference

so because wavefront .obj files dont contain all the required
information for 3d models in spring this extra file was needed to fill
in the missing pieces.

the file accompanies your mesh such that:

`objects3d/myobjmesh.obj`

`objects3d/myobjmesh.lua` (this is the meta info file)

variables are organised as such:

If you notice something is incorrect, fix it please\!

## Source

The engine source code which reads this file is viewable here:

  -
# General Formatting

check [Lua Documentation](http://www.lua.org/docs.html).

# Data Types

# Notes

  - each model-table must define EXACTLY one root-piece in its "pieces"
    sub-table
  - the script MUST return exactly one model-table (which may be named
    arbitrarily)
  - the tree must reference ONLY object names defined in the .obj file
  - a piece-table key may NOT be "name" or "offset" (these are reserved
    keywords)

# Sections

## meshname.lua

<code>

    meshname = {
        pieces = {
           ...
        },

        radius = 0,
        midpos = 0,
        tex1 = "",
        --tex2 = "",
        numpieces = 1,

        globalvertexoffset = true,
        localpieceoffset = true,
    }
    return meshname

</code>

##### meshname

name of your mesh...

## pieces

Specifies the hierarchy of objects <code>

    meshname = {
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
    return meshname

</code>

[Category:3D Models](Category:3D_Models "wikilink")