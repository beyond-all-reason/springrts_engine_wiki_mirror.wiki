# Grass

Grass is entirely optional, but can be customized via map parameters and
adds a nice touch to your map.

|                                                                      |                                                                                  |
| -------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| ![<File:Mapdev-grass.png>](Mapdev-grass.png "File:Mapdev-grass.png") | ![Mapdev-grass-example.png](Mapdev-grass-example.png "Mapdev-grass-example.png") |
| Example Grass Disribution                                            | In Game Result                                                                   |

# Specification

## mapinfo.lua

    local mapinfo = {
       ...
       smf = {
            ....
            grassmapTex = "",
            ....
       },
       ...
       resources = {
          ...
          grassBladeTex = "",
          grassShadingTex = "",
          ...
       },
       ...
       grass = {
          bladeWaveScale = 1.0,
          bladeWidth = 0.32,
          bladeHeight = 4.0,
          bladeAngle = 1.57,
          bladeColor = {0.59, 0.81, 0.57},
       },
       ...
    }

### Blade Wave Scale

Defaults to 1. It specifies how much the blades will wave in the wind.
Higher makes them wave more.

### Blade Height

Default is 4. Defines the length of the blade of grass in elmos.

### Blade Angle

Default is pi/4. It defines how much each blade of grass curves.

### Blade Color

does nothing when blade texture is set.

## Distribution Image

Formerly [Feature](Mapdev:features "wikilink") Map. Grass distribution
is defined by blue pixels, the more blue the pixel is (the closer to
blue 255 it is), the thicker grass will be at that location.

<table style="width:10%;">
<colgroup>
<col style="width: 1%" />
<col style="width: 8%" />
</colgroup>
<thead>
<tr class="header">
<th><p>File Location</p></th>
<th><p>The distribution map is an intermediary file compiled into the SMF/SMT files using <a href="MapConv" title="wikilink">MapConv</a> or <a href="MapConvNG" title="wikilink">MapConvNG</a>, it can also be specified in the mapinfo.lua</p></th>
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
<td><p>Greyscale</p></td>
</tr>
<tr class="even">
<td><p>Resolution</p></td>
<td><center>
<table>
<thead>
<tr class="header">
<th><p>Spring Map Size<sup>*</sup></p></th>
<th><p>pixels = Spring Map Size * 16</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>2</p></td>
<td><p>32</p></td>
</tr>
<tr class="even">
<td><p>4</p></td>
<td><p>64</p></td>
</tr>
<tr class="odd">
<td><p>6</p></td>
<td><p>96</p></td>
</tr>
<tr class="even">
<td><p>...</p></td>
<td><p>...</p></td>
</tr>
<tr class="odd">
<td><p>32</p></td>
<td><p>512</p></td>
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

## Shading Image

  - If a shading image is not present, the minimap will be used in its
    place.

| File Location | ./maps/                                                             |
| ------------- | ------------------------------------------------------------------- |
| File Format   | PNG, TGA                                                            |
| Colour Depth  | 8bpp                                                                |
| Channels      | RGB                                                                 |
| Resolution    | Any, recommended powers of two, will be stretched over the terrain. |

<center>

|                                                                                                          |                                                                                 |
| -------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| ![<File:Grassmap_Map_example.jpegâ€Ž>](Grassmap_Map_example.jpegâ€Ž "File:Grassmap_Map_example.jpegâ€Ž") | ![Grassmap_Map_ingame.jpg](Grassmap_Map_ingame.jpg "Grassmap_Map_ingame.jpg") |
| Example                                                                                                  | Result                                                                          |

</center>

## Blade Texture

Specify a texture for the individual grass blades. The grass blades go
from top to bottom, vertically.

| File Location | ./maps/                       |
| ------------- | ----------------------------- |
| File Format   | PNG, TGA                      |
| Colour Depth  | 8bpp                          |
| Channels      | RGB (alpha does nothing here) |
| Resolution    | Any                           |

<center>

|                                                                           |                                                                          |
| ------------------------------------------------------------------------- | ------------------------------------------------------------------------ |
| <https://springrts.com/mediawiki/images/3/36/Grass_blade_tex_testing.png> | <https://springrts.com/mediawiki/images/9/9f/Grass_blade_tex_ingame.PNG> |
| Example                                                                   | Result                                                                   |

</center>

# Forum Discussions

  - [Try to keep
    perspective](http://springrts.com/phpbb/viewtopic.php?f=13&t=27585)

[Category:Map Dev](Category:Map_Dev "wikilink")