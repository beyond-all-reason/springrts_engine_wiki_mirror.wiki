# Mini-Map

It is traditionally a simplified top down view of the battlefield, it
can also be an arbitrary image. It is used in the lobby when viewing and
selecting maps.

<center>

|                                                                            |                                                                    |
| -------------------------------------------------------------------------- | ------------------------------------------------------------------ |
| ![<File:Mapdev-diffuse.jpg>](Mapdev-diffuse.jpg "File:Mapdev-diffuse.jpg") | ![Minimap_example.jpg](Minimap_example.jpg "Minimap_example.jpg") |
| Example Minimap                                                            | Example of use                                                     |

Example

</center>

# Specification

## mapinfo.lua

<code>

    local mapinfo = {
       ...
       smf = {
          ...
          minimapTex = "",
          ...
       },
       ...
    }

</code>

## Image File

  - The mini map will update when the terrain is terraformed to reflect
    the changes.
  - The mini map is used as the grass shading map if a grass shading map
    hasn't been specified.

| File Location | This image is an intermediary file compiled into the SMF file using [MapConv](MapConv "wikilink") or [MapConvNG](MapConvNG "wikilink"), it can also be specified in the mapinfo.lua |
| ------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| File Format   | Any that Mapconv programs can use                                                                                                                                                   |
| Colour Depth  | 8bpp                                                                                                                                                                                |
| Channels      | RGB                                                                                                                                                                                 |
| Resolution    | 1024x1024                                                                                                                                                                           |

[Category:Map Dev](Category:Map_Dev "wikilink")