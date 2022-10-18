The buildpic is the small picture of a unit which appears in the build
menu of its constructor. Commonly it is 96x96 pixels in size, and it
must always be located in the `Unitpics/` directory.

Spring supports multiple image formats for buildpics. These formats are
<b>PCX</b>, <b>JPG</b>, <b>BMP</b>, <b>DDS</b> and <b>PNG</b>. By
default, Spring will try to load <b>unitname.dds</b>, where unitname is
the short name of your unit, if it isn't found it tries to load the next
image format depending on its priority (see below). To override this and
use a different (DevIL supported) image format, use the  UnitDef tag.

Here's a detailed list of the formats supported:

<div align="center">

<table width="90%" border="1">

<tr>

<th width="10%" bgcolor="#C0C0C0">

Priority

</th>

<th width="10%" bgcolor="#C0C0C0">

File Extension

</th>

<th width="30%" bgcolor="#C0C0C0">

Color Depth

</th>

<th width="50%" bgcolor="#C0C0C0">

Description

</th>

</tr>

<tr>

<td width="10%">

1

</td>

<td width="10%">

<b>DDS</b>

</td>

<td width="30%">

24-bit (16.7 million colors)
Slightly Lossy (compression)

</td>

<td width="50%" valign="top">

Nvidia's DirectX-enabled .dds format. This is how the maps in Spring are
stored. It offers compression, but it can be lossy. It is also difficult
to work with. Other formats are still recommended.

</td>

</tr>

<tr>

<td width="10%">

2

</td>

<td width="10%">

<b>PNG</b>

</td>

<td width="30%">

24-bit (16.7 million colors)
Non-Lossy

</td>

<td width="50%" valign="top">

New non-lossy, but still small in filesize, standard and with support
for alpha channels. It is now recommended for use in Spring.

</td>

</tr>

<tr>

<td width="10%">

3

</td>

<td width="10%">

<b>PCX</b>

</td>

<td width="30%">

8-bit (256 colors)
Lossy (palette)

</td>

<td width="50%" valign="top">

A PCX file. You're not limited to the Total Annihilation palette, but
only 256 colors pcx are supported. Quickest to use if you're converting
TA units since it's what TA uses but not recommended for use in Spring.

</td>

</tr>

<tr>

<td width="10%">

4

</td>

<td width="10%">

<b>BMP</b>

</td>

<td width="30%">

24-bit (16.7 million colors)
Non-Lossy

</td>

<td width="50%" valign="top">

A standard Windows bitmap file. Recommended because of the high color
depth and no loss due to compression or palette. However, BMP files are
notorious for having large filesizes.

</td>

</tr>

<tr>

<td width="10%">

none

</td>

<td width="10%">

<b>JPG</b>

</td>

<td width="30%">

24-bit (16.7 million colors)
Lossy (compression)

</td>

<td width="50%" valign="top">

A standard JPEG file. Excessive compression is not recommended since it
will reduce quality, but much smaller than BMP

</td>

</tr>

</table>

</div>

Although JPG will lose some quality compared to BMP its file size is
drastically smaller even on the lowest compression settings, this will
drastically reduce the size of your mod especially if it has a large
number of units. Also it has been noted that since spring loads things
on the fly large buildpic files can create lag when you first select a
factory or construction unit.

[Category:Game Dev](Category:Game_Dev "wikilink")