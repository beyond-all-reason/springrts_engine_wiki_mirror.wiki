# Metal

Metal maps are used for the built in resourcing scheme (Metal/Energy),
they define metal areas on a battlefield based upon the values in the
red channel of the metal map.

<center>

|                                                          |                                                                                              |
| -------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| ![Mapdev-metal.png](Mapdev-metal.png "Mapdev-metal.png") | ![<File:Mapdev-metal-example.png>](Mapdev-metal-example.png "File:Mapdev-metal-example.png") |
| Example Metal Map                                        | Ingame Result                                                                                |

Example

</center>

# Specification

## mapinfo.lua

  - [mapinfo.lua](Mapdev:mapinfo.lua "wikilink")

<!-- end list -->

    mapinfo ={
       ...
       maxMetal        = 0.02,
       extractorRadius = 500.0,
       autoShowMetal   = true,
       ...
       smf = {
            ....
            metalmapTex = "",
            ....
        },
        ...
    }

## Image File

  - The red value of pixel corresponds to the metal value.

<table style="width:10%;">
<colgroup>
<col style="width: 1%" />
<col style="width: 8%" />
</colgroup>
<thead>
<tr class="header">
<th><p>File Location</p></th>
<th><p>The metal map is an intermediary file compiled into the SMF file using <a href="MapConv" title="wikilink">MapConv</a> or <a href="MapConvNG" title="wikilink">MapConvNG</a>, it can also be specified in the mapinfo.lua.</p></th>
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
<td><p>256</p></td>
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

# Additional Information

## Patch Technique

If you do want perfect metal patches, use a 6x6 pixel pencil in your
image editor with a red value of 255. This combined with setting the
"MaxMetal" tag in the definitions to 1, will result in a perfect 2.0
metal generation per patch (using Balanaced Annihilation values). The
game use isn't the point however. The fact is that if you can predict
how much each spot will output (typically), using the "MaxMetal"
parameter, you can easily scale the values up and down. As an example of
another extreme, Evolution RTS dictates that all metal patches will
output 0.5 metal regardless of the map settings. So whether you need to
put a lot of thought into your metal map values depends entirely upon
the game for which you are creating the map.

[Category:Map Dev](Category:Map_Dev "wikilink")