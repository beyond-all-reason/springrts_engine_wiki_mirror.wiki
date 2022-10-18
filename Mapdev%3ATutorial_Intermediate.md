# Beginners Tutorial Stage 2

We continue on from [stage 1](Mapdev:Tutorial_Simple "wikilink") of the
beginners tutorial to add finer detail for the landscape, specular
highlights, features like trees, rocks etc. And change the lighting
conditions.

# What you will need

  - An image editor, such as [GIMP](http://www.gimp.org/) or [Adobe
    Photoshop](http://www.adobe.com/products/photoshop.html),
    [etc](http://en.wikipedia.org/wiki/List_of_raster_graphics_editors#List)
  - [7zip](http://www.7-zip.org/)
  - [The
    files](http://springfiles.com/spring/other/mapdev-stage1-working-files)
    we used in the [first stage](Mapdev:Tutorial_Simple "wikilink")
  - [Spring Features](Spring_Features "wikilink") -
    [archive](http://springfiles.com/spring/tools/spring-features)

There are a multitude of other tools you can use to make maps, however
for the purposes of this beginners tutorial, these are the only ones you
will need. Check the [tools](Mapdev:Main#Tools "wikilink") section for
more information.

# Download

  - [Download](http://springfiles.com/spring/other/mapdev-stage2-working-files)
    the finished working files
  - [Download](http://springfiles.com/spring/spring-maps/mapdev-stage2)
    the completed map archive

# Map Features

Map features are the extra bits and bobs added to a map that give it
extra bling eg. bushes, trees, houses, rocks etc. You can bundle them
with your map, or you can create a dependency to external archives like
[Spring Features](Spring_Features "wikilink"). For this tutorial we will
be depending on spring features.

<center>

|                                                                                           |                                                                                  |
| ----------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| ![Mapdev-features-without.jpg](Mapdev-features-without.jpg "Mapdev-features-without.jpg") | ![Mapdev-features-with.jpg](Mapdev-features-with.jpg "Mapdev-features-with.jpg") |
| Without Features                                                                          | With Features                                                                    |

Example

</center>

1.  move the downloaded [Spring Features](Spring_Features "wikilink")
    archive to your spring games folder
2.  Edit your mapinfo.lua file to include spring features as a
    dependency <code>
    ```
     depend      = {"Map Helper v1","Spring Features 1.0"},
    ```
    </code>
3.  Edit the ./mymap.sdd/mapconfig/featureplacer/set.lua file
4.  Under the `objectlist` subtable, add lines like the one below to
    place a feature
    <code>
        { name = 'name', x = 0 , z = 0 , rot = "0"},
    </code>
      - The names of the features are specified in the feature folder
        within the map spring features archive
      - Coordinate system is the same as when placing the start
        positions:
      - `rot` is the rotation around the `y` axis.
    eg. <code>
    ```
       objectlist = {
          { name = 'name', x = 0 , z = 0 , rot = "0"},
          { name = 'name', x = 0 , z = 0 , rot = "0"},
          { name = 'name', x = 0 , z = 0 , rot = "0"},
          { name = 'name', x = 0 , z = 0 , rot = "0"},
       },
    ```
    </code>

<center>

|                                                                         |
| ----------------------------------------------------------------------- |
| ![<File:Mapdev-coords.png>](Mapdev-coords.png "File:Mapdev-coords.png") |

</center>

# Specular Map

The [specular](Mapdev:specular "wikilink") map defines how shiny and the
colour of the shine that the terrain is, it is useful for ice & snow,
polished rock, metal, or wet ground types. The Specular map can be any
size, and is stretched over the terrain.

<center>

|                                                                                |                                                                       |
| ------------------------------------------------------------------------------ | --------------------------------------------------------------------- |
| ![Mapdev-spec_without.jpg](Mapdev-spec_without.jpg "Mapdev-spec_without.jpg") | ![Mapdev-spec_with.jpg](Mapdev-spec_with.jpg "Mapdev-spec_with.jpg") |
| Without Specular Map                                                           | With Specular Map                                                     |

Example

</center>

1.  Create a 1024x1024 RGB image
2.  Paint it such that only the areas you wish to be shiny have colour,
3.  Save the image to your working directory as spec_color.png
    <center>
    |                                                                                     |
    | ----------------------------------------------------------------------------------- |
    | ![<File:Mapdev-spec_color.jpg>](Mapdev-spec_color.jpg "File:Mapdev-spec_color.jpg") |
    | Example Specular Color Map                                                          |
    Example
    </center>
4.  Create another 1024x1024 greyscale image
5.  Paint it such that black is matt finish ie. light will be reflected
    no matter the viewing angle, and white is reflective finish ie light
    gets reflected at increasingly sharper viewing angle. you will
    probably want to keep it mostly grey to white.
6.  Save the image to your working directory as spec_exp.png
    <center>
    |                                                                               |
    | ----------------------------------------------------------------------------- |
    | ![<File:Mapdev-spec_exp.jpg>](Mapdev-spec_exp.jpg "File:Mapdev-spec_exp.jpg") |
    | Example Specular Exponent Map                                                 |
    Example
    </center>
7.  Combine the two images into one 1024x1024 RGBA image
8.  Save the result as "working
    directory"/mymapname.sdd/maps/specular.png

# Detail

[Detail maps](Mapdev:detail "wikilink") make the ground look great even
when you are really close to it.

<center>

|                                                                                  |                                                                         |
| -------------------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| ![Mapdev-splat-without.jpg](Mapdev-splat-without.jpg "Mapdev-splat-without.jpg") | ![Mapdev-splat-with.jpg](Mapdev-splat-with.jpg "Mapdev-splat-with.jpg") |
| Default Single Detail Map                                                        | Multiple Detail Maps                                                    |
| *\* Click on images for higher res*                                              |                                                                         |

Example

</center>

## Creating the details map

1.  Collect 4 detail textures that you would like to apply to your
    terrain and save them to your working directory. The detail textures
    will need to be tilable, and of the same resolution, resize them if
    necessary.
2.  Save the detail textures to your working directory as detail_1.png
    (detail_2.png etc.)
3.  Combine the 4 detail textures into an RGBA image.
4.  Save the combined result to "working
    directory"/mymap.sdd/maps/details.png

<center>

|                                                                            |                                                                            |
| -------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| ![<File:Mapdev-details.gif>](Mapdev-details.gif "File:Mapdev-details.gif") | ![<File:Mapdev-details.png>](Mapdev-details.png "File:Mapdev-details.png") |
| Individual Detail Textures                                                 | Combined Result                                                            |

Example

</center>

## Creating the details distribution map

4.  For each of the four detail textures:
    1.  Create an 512x512 greyscale image
    2.  Paint where you would like the detail texture to show, white for
        full strength, black for zero strength.
    3.  Save the image to your working directory as detail_1_dist.png
        (detail_2_dist.png etc.)
5.  Combine the 4 detail distribution maps into one RGBA image
6.  Save the result to "working
    directory"/mymap.sdd/maps/details_dist.png

<center>

|                                                                      |                                                                      |
| -------------------------------------------------------------------- | -------------------------------------------------------------------- |
| ![<File:Mapdev-ddist.gif>](Mapdev-ddist.gif "File:Mapdev-ddist.gif") | ![<File:Mapdev-ddist.png>](Mapdev-ddist.png "File:Mapdev-ddist.png") |
| Detail Distribution maps                                             | Combined Result                                                      |

Example

</center>

## Edit mapinfo.lua

1.  Open mapinfo.lua in a text editor
2.  Tweak the `texScales` and `texMults` values to achieve a good look.

<code>

```
   splats = {
      texScales = {0.02, 0.02, 0.01, 0.02},
      texMults  = {1.0, 0.7, 0.4, 1.0},
   },
```

</code>

<center>

|                                                        |
| ------------------------------------------------------ |
| ![Map_measure.png](Map_measure.png "Map_measure.png") |
| Splat Scales Illustrated                               |

</center>

# Lighting

could be fun to explain link to
[Mapdev:lighting](Mapdev:lighting "wikilink")

<table>
<caption>Examples</caption>
<tbody>
<tr class="odd">
<td><p>(Code goes here)</p></td>
<td><p>(example image goes here)</p></td>
</tr>
<tr class="even">
<td><p>(Code goes here)</p></td>
<td><p>(example image goes here)</p></td>
</tr>
<tr class="odd">
<td><p>(Code goes here)</p></td>
<td><p>(example image goes here)</p></td>
</tr>
<tr class="even">
<td><p>Example lighting variables</p></td>
<td><p>In game result</p></td>
</tr>
</tbody>
</table>

# Review

From this tutorial you have been able to really increase the detail
level of your map using: features, specular highlights, detail splatting
and lighting.

Working directory should look something similar to this:

    working directory
      |-mymapname.sdd/
      | |-features/
      | |-LuaGaia/
      | |-mapconfig/
      | | |-featureplacer/
      | | | |-set.lua
      | |-maphelper/
      | |-maps/
      | | |-ddist.png
      | | |-details.png
      | | |-mapdev-stage2.smf
      | | |-mapdev-stage2.smt
      | | |-specular.png
      | |-objects3d/
      | |-unittextures/
      | |-mapinfo.lua
      | |-mapoptions.lua
      |-ddist1.png
      |-ddist2.png
      |-ddist3.png
      |-ddist4.png
      |-detail_1.png
      |-detail_2.png
      |-detail_3.png
      |-detail_4.png
      |-diffuse.png
      |-grasmap.png
      |-heightmap.png
      |-metalmap.png
      |-minimap.png
      |-spec_color.png
      |-spec_exp.png

# Finalizing

Continue to [this page](Mapdev:Tutorial_Finalizing "wikilink") to
compile and archive your map for play

# I Want More

This concludes the Beginners tutorial, there are loads more things you
can do with maps so have a look through the
[documentation](Mapdev:Main "wikilink") and think out of the box

(show pictures of novel concepts, like bridges, scripted terrain, map
borders etc.

[Category:Map Dev](Category:Map_Dev "wikilink")