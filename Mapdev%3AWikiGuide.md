# Style and format guide for mapdev wiki pages

## Technical Pages

the structure of a technical page should be thus:

  - title
  - short description of the pages content
  - pretty Images
  - Specification

<!-- end list -->

  -
    this means the exact format for text, images, file locations,
    naming, etc

<!-- end list -->

  - (optional)implementation

<!-- end list -->

  -
    engine details on how its put into the game if relevant, also if
    there are multiple ways to use the information, most of the time i
    expect this section will be removed

<!-- end list -->

  - (optional)History

<!-- end list -->

  -
    relevant history as to why the feature is how it is, i expect this
    section to be removed in most cases

<!-- end list -->

  - (optional)additional Information

<!-- end list -->

  -
    for curiosity's sake if someone has more information on the subject
    they wish to add, such as with the terrain additional information
    regarding ROAM algorithms, etc.. i expect this section to be removed
    in most cases

<!-- end list -->

  - (optional)forum discussion

<!-- end list -->

  -
    forum links relating to the feature that are useful

## Howto's

Should attempt to deal with one thing at a time, and not try to be a
"how to make the best map ever" type thing, keep it focused on one
thing, keep it neat.

## Common Problems

if the description and solution to the problem can be fit into a couple
of paragraphs, there is no need to make a new page for it, just chuck it
under the heading on the main page.

# Page Elements

## Infobox

use the infobox template for tips and cautions

`eg.`

    {{Tip|blah blah blah}}

    {{Caution|blah blah blah}}

## FIXME

Wherever there is information missing that needs adding use  tags

    {{FIXME}}

Later people can use [this
page](Special:WhatLinksHere/Template:FIXME "wikilink") to know what
needs work

## Example Image

    <center>
    {| class="wikitable"
    |+ Example
    | [[File:imagename.jpg|File:imagename.jpg]] || [[File:imagename.png|File:imagename.png]]
    |-
    ! Example Image !! Ingame Result
    |}</center>

<center>

|                                       |                                       |
| ------------------------------------- | ------------------------------------- |
| (link image here with max height 256) | (link image here with max height 256) |
| Example Image                         | Ingame Result                         |

Example

</center>

## Image Spec

    {| class="wikitable" width="100%"
    ! width="15%" | File Location
    | file path relative to root of map folder
    |-
    ! File Format
    | What file format can be used.
    |-
    ! Colour Depth
    | bits per pixel
    |-
    ! Channels
    | what colour channels
    |-
    ! Resolution
    | Either an exact value, a description or below.
    <center>
    {| class="wikitable" style="text-align: center;"
    !Spring Map Size<sup>*</sup>
    !pixels = Spring Map Size * 512
    |-
    | 2
    | 1024
    |-
    | 4
    | 2048
    |-
    | 6
    | 3072
    |-
    | ...
    | ...
    |-
    | 32
    | 16 384
    |-
    | style="text-align: left;font-style:italic" colspan=2 | * must be multiples of 2
    |}</center>
    |}

<table style="width:10%;">
<colgroup>
<col style="width: 1%" />
<col style="width: 8%" />
</colgroup>
<thead>
<tr class="header">
<th><p>File Location</p></th>
<th><p>file path relative to root of map folder</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>File Format</p></td>
<td><p>What file format can be used.</p></td>
</tr>
<tr class="even">
<td><p>Colour Depth</p></td>
<td><p>bits per pixel</p></td>
</tr>
<tr class="odd">
<td><p>Channels</p></td>
<td><p>what colour channels</p></td>
</tr>
<tr class="even">
<td><p>Resolution</p></td>
<td><p>Either an exact value, a description or below.</p>
<center>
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

[Category:Map Dev](Category:Map_Dev "wikilink")