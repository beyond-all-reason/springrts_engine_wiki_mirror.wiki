# Parallax Texture

modifies the diffuse, normal, and specular TEXTURE COORDINATES before
sampling is done

description as to why you want to use Parallax textures.

<center>

<table>
<caption>Example</caption>
<tbody>
<tr class="odd">
<td><p>needs image file</p></td>
<td><p>needs image file</p></td>
</tr>
<tr class="even">
<td><p>Without Parallax Map</p></td>
<td><p>With Parallax Map</p></td>
</tr>
</tbody>
</table>

</center>

# Specification

## mapinfo.lua

The relevant sections of the
[mapinfo.lua](Mapdev:mapinfo.lua "wikilink")

    local mapinfo = {
       ...
       resources = {
          ...
          parallaxHeightTex = "parallax.png",
          ...
       },
       ...
    }

## Image File

| File Location | ./maps/                                                                                                                                                |
| ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| File Format   | PNG, TGA                                                                                                                                               |
| Colour Depth  | 8bpp                                                                                                                                                   |
| Channels      | RGBA                                                                                                                                                   |
| Resolution    | Any, recommended powers of two, will be stretched over the terrain. Should be the same size as the [Mapdev:specular](Mapdev:specular "wikilink") image |

needs cleaning.

    height, scale, and bias parameters are packed
    as follows to produce a texel offset-factor f

    h = (parallaxHeightTex.r * 65280 + parallaxHeightTex.g * 256) / 65536
    s = (parallaxHeightTex.b)
    b = (parallaxHeightTex.a - 0.5)
    f = h * s + b

# Forum Discussions

  - [Parallax
    Maps?](http://springrts.com/phpbb/viewtopic.php?f=13&t=29108)

[Category:Map Dev](Category:Map_Dev "wikilink")