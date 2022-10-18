# Normal Texture

Gives the terrain a normal map. This can be used to suggest small
surface details while keeping terrain flat. The RGB channels determine
the XYZ of the new surface normal (in tangent space), while the alpha
channel determines how much of the original surface normal is kept.

[This GIMP plugin](https://code.google.com/p/gimp-normalmap/) provides
various ways to convert heightmaps into normal maps.

<center>

<table>
<caption>Example</caption>
<tbody>
<tr class="odd">
<td><p>needs image file</p></td>
<td><p>needs image file</p></td>
</tr>
<tr class="even">
<td><p>Without Normal Map</p></td>
<td><p>With Normal Map</p></td>
</tr>
</tbody>
</table>

</center>

# Important Info

  - The normal map effect will \*not\* be shown unless you have a
    specular map defined. It can be as simple as a full-black with
    full-black alpha image, TGA 32-bit format is recommended.
  - If you want to merge two normal maps, for instance, one for the
    terrain and one for the resources (metal, geo vents), it's not as
    simple as it might sound if you want to do it properly. You can read
    about it in detail
    [here](http://wiki.polycount.com/wiki/Normal_map). The "Whiteout"
    technique is recommended, there is a Photoshop action available for
    it
    [here](https://polycount.com/discussion/163801/udn-and-whiteout-normal-map-blending-photoshop-actions)

# Specification

## mapinfo.lua

The relevant sections of the
[mapinfo.lua](Mapdev:mapinfo.lua "wikilink")

    local mapinfo = {
       ...
       resources = {
          ...
          detailNormalTex = "normal.png",
          ...
       },
       ...
    }

## Image File

| File Location | ./maps/                                                             |
| ------------- | ------------------------------------------------------------------- |
| File Format   | PNG, TGA                                                            |
| Colour Depth  | 8bpp                                                                |
| Channels      | RGBA                                                                |
| Resolution    | Any, recommended powers of two, will be stretched over the terrain. |

    Modifies the shading normal as follows

    shadingNormal.xyz = NORMALIZE(terrainNormal.xyz * (1 - detailNormalTex.a)
                                   + detailNormalTex.rgb)

[Category:Map Dev](Category:Map_Dev "wikilink")