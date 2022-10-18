# Terrain Types

Type Maps or terrain Types allow altering the speed of units, and the
mount of deformation.

<center>

|                    |
| ------------------ |
| ( Example typemap) |
| Example Typemap    |

</center>

Spring already provides speed alteration, with pathing optimisation
based on terrain incline. Units will always take the "road" if its
completely flat and have to travel a fair distance along otherwise
uneven terrain.

Type maps use in deformation can show distinction between terrains like
sand, rock, etc. This will suffer from edges between hardness levels
having different heights after deformation, however it can be somewhat
mitigated by making transitional typemaps with multiple hardness levels.

Use sparingly, with obvious visual indicators in the texture image.

# Specification

## mapinfo.lua

The relevant sections of the mapinfo.lua file are in the [terrainTypes
subtable](Map_Making:mapinfo.lua#terrainTypes "wikilink")

<code>

    local mapinfo = {
       ...
       smf = {
            ....
            typemapTex = "",
            ....
        },
        ...
       terrainTypes = {
          [0] = {
             name = "Default",
             hardness = 1.0,
             receiveTracks = true,
             moveSpeeds = {
                tank  = 1.0,
                kbot  = 1.0,
                hover = 1.0,
                ship  = 1.0,
             },
          },
          [1]  = {
             ...
          },
          ...
       },
       ...
    }

</code>

## Image File

An 8bpp greyscale image has 256 values for grey. each value represents a
different terrain type, so you can have 256 different terrains, starting
at zero(black)(default) to 255(white)

<table style="width:10%;">
<colgroup>
<col style="width: 1%" />
<col style="width: 8%" />
</colgroup>
<thead>
<tr class="header">
<th><p>File Location</p></th>
<th><p>The metal map is an intermediary file compiled into the SMF file using <a href="MapConv" title="wikilink">MapConv</a> or <a href="MapConvNG" title="wikilink">MapConvNG</a>, it can also be specified in the mapinfo.lua</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>File Format</p></td>
<td><p>Any that the Mapconv programs support</p></td>
</tr>
<tr class="even">
<td><p>Colour Depth</p></td>
<td><p>8bpp</p></td>
</tr>
<tr class="odd">
<td><p>Channels</p></td>
<td><p>Greyscale</p></td>
</tr>
<tr class="even">
<td><p>Resolution</p></td>
<td><center>
<table>
<thead>
<tr class="header">
<th><p>Spring Map Size<sup>*</sup></p></th>
<th><p>pixels = Spring Map Size * 32</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>2</p></td>
<td><p>64</p></td>
</tr>
<tr class="even">
<td><p>4</p></td>
<td><p>128</p></td>
</tr>
<tr class="odd">
<td><p>6</p></td>
<td><p>192</p></td>
</tr>
<tr class="even">
<td><p>...</p></td>
<td><p>...</p></td>
</tr>
<tr class="odd">
<td><p>32</p></td>
<td><p>1024</p></td>
</tr>
<tr class="even">
<td><p>* must be multiples of 2</p></td>
<td></td>
</tr>
</tbody>
</table>
</center></td>
</tr>
</tbody>
</table>

# Forum Discussions

  - [Typemap rant
    thread.](http://springrts.com/phpbb/viewtopic.php?f=13&t=21669)

[Category:Map Dev](Category:Map_Dev "wikilink")