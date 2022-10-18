# Details

Needs description here

<center>

<table>
<caption>Example</caption>
<tbody>
<tr class="odd">
<td><p>needs image</p></td>
<td><figure>
<img src="Mapdev-splat-without.jpg" title="Mapdev-splat-without.jpg" alt="Mapdev-splat-without.jpg" width="330" /><figcaption>Mapdev-splat-without.jpg</figcaption>
</figure></td>
</tr>
<tr class="even">
<td><p>Example Detail Texture</p></td>
<td><p>Ingame Result</p></td>
</tr>
<tr class="odd">
<td><p><em>* Click on images for higher res</em></p></td>
<td></td>
</tr>
</tbody>
</table>

</center>

# Specification

## mapinfo.lua

    local mapinfo = {
       ...
       resources = {
          ...
          detailTex = "",
          ...
       },
       ...
    }

## Image File

| File Location | ./maps/                                  |
| ------------- | ---------------------------------------- |
| File Format   | PNG, TGA, BMP, DDS                       |
| Colour Depth  | 8bpp                                     |
| Channels      | RGB                                      |
| Resolution    | Any powers of two, eg. 256, 512, 1024... |

[Category:Map Dev](Category:Map_Dev "wikilink")