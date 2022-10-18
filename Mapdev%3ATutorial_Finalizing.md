# Finalizing

This page describes how to compile some of the texture files into the
smf smt files, test your map, archive the map using 7zip and upload to
springfiles.com

# Review

Following stage one of the beginners tutorial you will have some
intermediary files ready to convert into the SMF and SMT map format:

  - heightmap.png
  - metalmap.png
  - diffuse.png
  - mini.bmp
  - grassmap.png

There is also the [terrain type](Mapdev:terraintype "wikilink") map but
thats not covered in these tutorials

# Compiling the smf and smt files

<table>
<thead>
<tr class="header">
<th><p>springMapConvNG (Windows/Linux)</p></th>
<th><ol>
<li>Open up the terminal and navigate to your working directory</li>
<li>Generate the mymapname.smf and mymapname.smt files by runing mapconv with these options:
<pre><code>springMapConvNG -t diffuse.png -h heightmap.png -m metalmap.png
-v grassmap.png -minimap mini.bmp -ct 1 -o mymapname</code></pre></li>
<li>Copy the smf and smt files to the ./mymapname.sdd/maps/ directory (Do not rename!)</li>
</ol></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>smf_tools (Windows/Linux)</p></td>
<td><ol>
<li>Open up the terminal and navigate to your working directory</li>
<li>Generate the mymapname.smt and mymapname.smt.csv (tilemap) with this command:
<pre><code>smt_convert -vf --smt -o mymapname.smt --tilesize 32x32 diffuse.png</code></pre></li>
<li>Generate the mymapname.smf file with this command:
<pre><code>smf_cc -vf --height height.png --metal metal.png --map mymapname.smt.csv --grassmap grassmap.png --minimap minimap.png mymapname.smt</code></pre></li>
<li>Copy the smf and smt files to the ./mymapname.sdd/maps/ directory (Do not rename!)</li>
</ol></td>
</tr>
<tr class="even">
<td><p>MapConv (Windows)</p></td>
<td><ol>
<li>In mapconv directory: right click, new file, mymapname.bat</li>
<li>Edit in text editor, put in these options:
<pre><code>MapConv -i -c 0 -x 256 -n 10 -o mymapname.smf -t diffuse.png -a
heightmap.png -m metalmap.png -v grassmap.png</code></pre></li>
<li>Depending on the desired quality add:
<pre><code>Fastest compile, lowest quality:

 -z &quot;nvdxt.exe -dxt1a -nmips 4 -quick -file&quot;

Medium speed, good quality: (CUDA version, requires nvidia 8 or higher series gfx card)

 -q

Slow, great quality: (Nothing)

Slower, best possible quality:

-z &quot;nvdxt.exe -dxt1a -nmips 4 -Sinc -quality_highest -file&quot;</code></pre></li>
<li>Make sure mini.bmp is in the same directory as the mymapname.bat</li>
<li>Generate the mymapname.smf and mymapname.smt files by executing mymapname.bat file</li>
<li>Copy the smf and smt files to the ./mymapname.sdd/maps/ directory (Do not rename!)</li>
</ol></td>
</tr>
<tr class="odd">
<td><p>Mac</p></td>
<td></td>
</tr>
</tbody>
</table>

# Testing the map

Copying the sdd directory to your spring maps folder will allow spring
to recognise it as a map, this way you can tweak parameters and test
things before archiving it for distribution.

# Archiving

Archiving the map creates a single file with smaller overall size for
easy distribution.

1.  Create a new 7zip archive containing the contents of the sdd
    folder.(see below for platform specific instructions)
2.  Copy the archive to maps folder to test

<table>
<thead>
<tr class="header">
<th><p>Linux</p></th>
<th><ol>
<li>Open a terminal and navigate to your sdd directory</li>
<li>Run the following command:</li>
</ol>
<dl>
<dt></dt>
<dd><code>7z a -ms=off mymapname.sd7 *</code>
</dd>
</dl></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>Windows</p></td>
<td><figure>
<img src="Examplearchivewith7zip.jpg" title="Examplearchivewith7zip.jpg" alt="Examplearchivewith7zip.jpg" width="512" /><figcaption>Examplearchivewith7zip.jpg</figcaption>
</figure></td>
</tr>
<tr class="even">
<td><p>Mac</p></td>
<td></td>
</tr>
</tbody>
</table>

# Uploading to springfiles.com

1.  Head on over to [springfiles.com](http://www.springfiles.com) and
    create an account
2.  Select upload from the main horizontal menu
3.  Fill out as much as you can
4.  Post to [map
    creation](http://springrts.com/phpbb/viewforum.php?f=13) subforum
    with something like "\[new map\]" in the subject line so as to
    increase visibiity.

# Congratulations

Your map is set free into the wilds of the internet. We sincerely hope
its well loved.

Please browse the [Map Development](Mapdev:Main "wikilink") wiki pages
for more ways to make awesome maps. Please help us make this wiki as
comprehensive as possible, if you see something missing don't hesitate
to jump in and add it.

Additionally, now you have gotten into maps, perhaps other areas of
spring development may interest you. Check out the [Game
development](Game_and_Unit_development "wikilink") pages.

For help and discussions please visit the
[forums](http://springrts.com/phpbb/viewforum.php?f=13)

Good Luck.

[Category:Map Dev](Category:Map_Dev "wikilink")