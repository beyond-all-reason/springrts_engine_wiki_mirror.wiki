# Features

Map features are the bits and bobs that give maps more bling, such as
rocks, trees, etc.

<center>

|                                                                                  |
| -------------------------------------------------------------------------------- |
| ![Mapdev-features-with.jpg](Mapdev-features-with.jpg "Mapdev-features-with.jpg") |

Example

</center>

# Specification

## Feature List

All features on a map are listed in the
[set.lua](Mapdev:set.lua "wikilink")

## Feature

The features themselves are complex enough to warrant their own set of
pages.

# Additional Information

  - **[Spring Features](Spring_Features "wikilink")** is a mod archive
    filled with useful objects.
  - **[FeaturePlacer](Map_Making:_Feature_Placer "wikilink")** is an
    ingame tool to help with adding features to your map.

# History

## Feature Map

Feature maps are a single RGB image where features such as grass,
geothermal vents and trees, as well as structures, etc were "placed"
using pixels on the image. This method was extremely imprecise and
involved recompiling the map many times in order to simply move a tree
from one location to another. They are still used for the purpose of
placing [grass](Mapdev:grass "wikilink")

<center>

|                                                                      |                                                                                  |
| -------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| ![<File:Mapdev-grass.png>](Mapdev-grass.png "File:Mapdev-grass.png") | ![Mapdev-grass-example.png](Mapdev-grass-example.png "Mapdev-grass-example.png") |
| Example Feature Map                                                  | Ingame Result                                                                    |

</center>

### Specification

<table style="width:10%;">
<colgroup>
<col style="width: 1%" />
<col style="width: 8%" />
</colgroup>
<thead>
<tr class="header">
<th><p>File Location</p></th>
<th><p>The feature map is an intermediary file compiled into the SMF/SMT files using <a href="MapConv" title="wikilink">MapConv</a> or <a href="MapConvNG" title="wikilink">MapConvNG</a>.</p></th>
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
<td><p>RGB</p></td>
</tr>
<tr class="even">
<td><p>Resolution</p></td>
<td><center>
<table>
<thead>
<tr class="header">
<th><p>Spring Map Size<sup>*</sup></p></th>
<th><p>pixels = Spring Map Size * 64</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>2</p></td>
<td><p>128</p></td>
</tr>
<tr class="even">
<td><p>4</p></td>
<td><p>256</p></td>
</tr>
<tr class="odd">
<td><p>6</p></td>
<td><p>284</p></td>
</tr>
<tr class="even">
<td><p>...</p></td>
<td><p>...</p></td>
</tr>
<tr class="odd">
<td><p>32</p></td>
<td><p>2048</p></td>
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

[Category:Map Dev](Category:Map_Dev "wikilink")