# Diffuse

The colour of the terrain, then modified with the lighting values in
mapinfo.lua

<center>

|                                                                            |                                                                                                    |
| -------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| ![<File:Mapdev-diffuse.jpg>](Mapdev-diffuse.jpg "File:Mapdev-diffuse.jpg") | ![<File:Mapdev-diffuse-example.png>](Mapdev-diffuse-example.png "File:Mapdev-diffuse-example.png") |
| Example Diffuse Map                                                        | Ingame Result                                                                                      |

Example

</center>

# Specification

## mapinfo.lua

The relevant sections of the mapinfo.lua file that effect the colour of
the ground are in the [Lighting
subtable](Map_Making:mapinfo.lua#Lighting "wikilink")

    local mapinfo = {
       ...
       lighting = {
          ...
          --// ground lighting
          groundAmbientColor  = {0.5, 0.5, 0.5},
          groundDiffuseColor  = {0.5, 0.5, 0.5},
          groundSpecularColor = {0.1, 0.1, 0.1},
          groundShadowDensity = 0.8,
          ...
       },
       ...
    }

## Image File

<table style="width:10%;">
<colgroup>
<col style="width: 1%" />
<col style="width: 8%" />
</colgroup>
<thead>
<tr class="header">
<th><p>File Location</p></th>
<th><p>The diffuse texture is chopped into 32x32 pixel tiles compressed using DXT1 and compiled into the smt using <a href="MapConv" title="wikilink">MapConv</a> or <a href="MapConvNG" title="wikilink">MapConvNG</a>.</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>File Format</p></td>
<td><p>Any that Mapconv programs support</p></td>
</tr>
<tr class="even">
<td><p>Colour Depth</p></td>
<td><p>8bpp</p></td>
</tr>
<tr class="odd">
<td><p>Channels</p></td>
<td><p>RGBA</p></td>
</tr>
<tr class="even">
<td><p>Resolution</p></td>
<td><center>
<table>
<thead>
<tr class="header">
<th><p>Spring Map Size<sup>*</sup></p></th>
<th><p>pixels = Spring Map Size * 512</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>2</p></td>
<td><p>1024</p></td>
</tr>
<tr class="even">
<td><p>4</p></td>
<td><p>2048</p></td>
</tr>
<tr class="odd">
<td><p>6</p></td>
<td><p>3072</p></td>
</tr>
<tr class="even">
<td><p>...</p></td>
<td><p>...</p></td>
</tr>
<tr class="odd">
<td><p>32</p></td>
<td><p>16 384</p></td>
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

## Compression

The DXT1 compression is lossy, but in a consistent manner. all 32x32
tiles will have exactly the same size. To reduce the number of tiles
saved in tile file(SMT) you can align graphical elements to a 32x32
pixel grid. MapConv can detect that a tile is repeated and reference it
only once. This means that any repetition of the diffuse image, so long
as it is aligned to a 32x32 pixel grid will result in a reduction in
size.

  - Use tiled textures that are multiples of 32x32 in dimensions.
  - Place features like geovents and metal spots on a 32x32 grid.
  - Repeat as much as possible on a 32x32 pixel grid.

[Category:Map Dev](Category:Map_Dev "wikilink")