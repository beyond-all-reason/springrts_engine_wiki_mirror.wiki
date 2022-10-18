# Height

The height of the terrain is generally defined with a greyscale
displacement map with black representing the lowest point on the terrain
and white the highest. The height of the terrain can also be modified in
game via lua scripting.

<center>

|                                                             |                                                                                                 |
| ----------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| ![Mapdev-height.png](Mapdev-height.png "Mapdev-height.png") | ![<File:Mapdev-height-example.png>](Mapdev-height-example.png "File:Mapdev-height-example.png") |
| Example Height Map                                          | Ingame Result                                                                                   |

Example

</center>

# Specification

## mapinfo.lua

  - [Mapdev:mapinfo.lua](Mapdev:mapinfo.lua "wikilink")

<code>

    local mapinfo = {
       ...
       smf = {
          minHeight = 1000,
          maxHeight = -300,
          ...
       },
       ...
    }

</code>

### minHeight and maxHeight

Any values below zero are underwater, see
[Mapdev:water](Mapdev:water "wikilink")

## Image File

<table style="width:10%;">
<colgroup>
<col style="width: 1%" />
<col style="width: 8%" />
</colgroup>
<thead>
<tr class="header">
<th><p>File Location</p></th>
<th><p>The height map is an intermediary file compiled into the SMF/SMT files using <a href="MapConv" title="wikilink">MapConv</a> or <a href="MapConvNG" title="wikilink">MapConvNG</a>.</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>File Format</p></td>
<td><p>Any that the Mapconv programs support</p></td>
</tr>
<tr class="even">
<td><p>Colour Depth</p></td>
<td><p>16bpp recommended, however 8bpp will work.</p></td>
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
<th><p>pixels = Spring Map Size * 64 + 1</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>2</p></td>
<td><p>129</p></td>
</tr>
<tr class="even">
<td><p>4</p></td>
<td><p>257</p></td>
</tr>
<tr class="odd">
<td><p>6</p></td>
<td><p>385</p></td>
</tr>
<tr class="even">
<td><p>...</p></td>
<td><p>...</p></td>
</tr>
<tr class="odd">
<td><p>32</p></td>
<td><p>2049</p></td>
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

### 8 vs 16 bpp

These two images show the differences in prescision that the bit depth
of the image makes. The effect has been exaggerated here for clarity.

<center>

|                                  |                                     |
| -------------------------------- | ----------------------------------- |
| ![8bpp.png](8bpp.png "8bpp.png") | ![16bpp.png](16bpp.png "16bpp.png") |
| 8bpp                             | 16bpp                               |

</center>

### \+1 pixel

When each pixel represents a vertex you need one extra pixel than the
number of quads you are attempting to represent

<center>

|                                                                                                                             |
| --------------------------------------------------------------------------------------------------------------------------- |
| ![Height_texture_map_vertex_example.png](Height_texture_map_vertex_example.png "Height_texture_map_vertex_example.png") |

Representation

</center>

# Additional Information

## ROAM terrain engine

  - Official ROAM [page](http://www.cognigraph.com/ROAM_homepage/)
  - Gamasutra has a nice
    [article](http://www.gamasutra.com/view/feature/3188/realtime_dynamic_level_of_detail_.php)
    on ROAM
  - various other
    [implementations](http://vterrain.org/LOD/Implementations/) of LOD
    terrain

[Category:Map Dev](Category:Map_Dev "wikilink")