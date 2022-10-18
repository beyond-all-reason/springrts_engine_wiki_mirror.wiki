# Sky Box

Is a cubemap projection of a skyline used to enhance the background of
the map.

<center>

|                                                            |                                                          |
| :--------------------------------------------------------: | -------------------------------------------------------- |
|  ![Skyboxsimple.gif](Skyboxsimple.gif "Skyboxsimple.gif")  | ![Cloudysunset.jpg](Cloudysunset.jpg "Cloudysunset.jpg") |
| Example cube cross before assembling to dds cubemap format | Ingame Result                                            |

Example

</center>

# Specification

## mapinfo.lua

The relevant sections of the mapinfo.lua file that effect the colour of
the ground are in the [atmosphere
subtable](Map_Making:mapinfo.lua#atmosphere "wikilink")

<code>

    local mapinfo = {
       ...
       atmosphere = {
          ...
          skyBox = "",
          ...
       },
       ...
    }

</code>

## Image File

| File Location | ./maps/                                        |
| ------------- | ---------------------------------------------- |
| File Format   | DXT1 compressed dds cubemap                    |
| Colour Depth  | 4bpp                                           |
| Channels      | RGB                                            |
| Resolution    | Powers of two, recommended higher than 512x512 |

# Additional Information

## Howto's

  - [Mapdev:Howto_skybox](Mapdev:Howto_skybox "wikilink")
  - [howto
    with 3dsmax](http://judegodin.wordpress.com/2011/12/06/how-the-hell-do-i-make-a-cubemap/)
  - [cgtextures.com](http://www.cgtextures.com/content.php?action=tutorial&name=cubemaps)
  - [polycount.net](http://wiki.polycount.net/CubeMap#Software)
  - [wikipedia](http://en.wikipedia.org/wiki/Cube_mapping)

[Category:Map Dev](Category:Map_Dev "wikilink")