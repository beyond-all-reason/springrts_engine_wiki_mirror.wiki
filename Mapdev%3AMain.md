# Map Development

Maps are the fields on which the battles are fought, made with the
implicit contract that they shall not alter game mechanics. They are
made up of images and text files which describe the environment and its
features, such as height, colour, background, details features,
atmosphere and lighting etc. These images and text files are then
compressed into a 7zip archive for distribution.

<center>

|                                                       |
| ----------------------------------------------------- |
| ![Screen00364.jpg](Screen00364.jpg "Screen00364.jpg") |

In-Game Screenshot

</center>

# Beginners Tutorial

This beginners tutorial is split into three parts, the basic stuff, the
more advanced basic stuff, and how to compile and create a map archive
for distribution. It is intended to get you started, when you are
comfortable with the concepts, please look over the technical
documentation to further your knowledge.

  - [Stage 1](Mapdev:Tutorial_Simple "wikilink")
  - [Stage 2](Mapdev:Tutorial_Intermediate "wikilink")
  - [Finalizing](Mapdev:Tutorial_Finalizing "wikilink")

# Blueprint

Due to the amount of boiler plate files needed to create a fairly
feature complete map, [Jk](User:Jk "wikilink") has created a blueprint
map to get things started

  - [Link to blueprint
    zip](https://github.com/jk3064/Map-Blueprint/archive/master.zip)

# Technical Documentation

  - **General**

<!-- end list -->

  - [mapinfo.lua](Mapdev:mapinfo.lua "wikilink")
  - [set.lua](Mapdev:set.lua "wikilink") - feature set
  - [SMT format](Mapdev:SMT_format "wikilink")
  - [SMF format](Mapdev:SMF_format "wikilink")
  - [Gamedev:Archives](Gamedev:Archives "wikilink")
  - [Mapdev:sounds](Mapdev:sounds "wikilink")
  - [Mapdev:performance](Mapdev:performance "wikilink")
  - [springignore.txt](springignore.txt "wikilink")

<!-- end list -->

  - **Terrain Shading**

<!-- end list -->

  - [Mapdev:diffuse](Mapdev:diffuse "wikilink")
  - [Mapdev:detail](Mapdev:detail "wikilink")
  - [Mapdev:splatdetail](Mapdev:splatdetail "wikilink")
  - [Mapdev:splatdetailnormals](Mapdev:splatdetailnormals "wikilink")
  - [Mapdev:specular](Mapdev:specular "wikilink")
  - [Mapdev:normal](Mapdev:normal "wikilink")
  - [Mapdev:parallax](Mapdev:parallax "wikilink")
  - [Mapdev:skyreflectmod](Mapdev:skyreflectmod "wikilink")
  - [Mapdev:lightemission](Mapdev:lightemission "wikilink")

<!-- end list -->

  - **Terrain Features**

<!-- end list -->

  - [Mapdev:height](Mapdev:height "wikilink")
  - [Mapdev:metal](Mapdev:metal "wikilink")
  - [Mapdev:terraintype](Mapdev:terraintype "wikilink")
  - [Mapdev:grass](Mapdev:grass "wikilink")
  - [Mapdev:features](Mapdev:features "wikilink")
  - [Mapdev:water](Mapdev:water "wikilink")
  - [Mapdev:borders](Mapdev:borders "wikilink")
  - [Mapdev:minimap](Mapdev:minimap "wikilink")

<!-- end list -->

  - **Environment**

<!-- end list -->

  - [Mapdev:skybox](Mapdev:skybox "wikilink")
  - [Mapdev:lighting](Mapdev:lighting "wikilink")
  - [Mapdev:atmosphere](Mapdev:atmosphere "wikilink")

# Scripting

  - [Mapdev:MapOptions](Mapdev:MapOptions "wikilink")
  - [Mapdev:LuaShaders](Mapdev:LuaShaders "wikilink")
  - [Mapdev:Mutators](Mapdev:Mutators "wikilink") [forum
    discussion](http://springrts.com/phpbb/viewtopic.php?f=13&t=21808)

# Howto's

  - [Mapdev:Howto_voidwater/space](Mapdev:Howto_voidwater/space "wikilink")
  - [Mapdev:Howto_spring_features_v1](Mapdev:Howto_spring_features_v1 "wikilink")
  - [Mapdev:Howto_skybox](Mapdev:Howto_skybox "wikilink")
  - [Making a height map with
    Blender](Mapdev:howto_height_blender "wikilink")

# Tools

A big list of tools used in developing spring games and assets:

  - [Map,_Game,_And_Unit_Development_Programs](Map,_Game,_And_Unit_Development_Programs "wikilink")

# Resources

  - [Metal Spot
    Resources](https://github.com/eronoobos/spring-metal-spot-resources)

## Specific to Map Development

| Tool                                                                    | Windows                                                  | Linux | MacOS |
| ----------------------------------------------------------------------- | -------------------------------------------------------- | ----- | ----- |
| [MapConv](MapConv "wikilink")                                           | Yes                                                      |       |       |
| [MapConvNG](MapConvNG "wikilink")                                       | Yes                                                      | Yes   |       |
| [Mapdeconv](Mapdeconv "wikilink")                                       | Yes                                                      |       |       |
| [smf_decompiler](smf_decompiler "wikilink")                            | Yes                                                      | Yes   | Yes   |
| Start Position Editor                                                   | [Yes](http://springfiles.com/spring/tools/mapping-tools) |       |       |
| Das Bruce's Mapconv Frontend                                            | [Yes](http://springfiles.com/spring/tools/mapping-tools) |       |       |
| FrostRegen's [SpringMapEdit](Maps:SpringMapEdit "wikilink")             | yes                                                      | yes   | yes   |
| [Enetheru's smf_tools](https://github.com/enetheru/smf_tools/releases) |                                                          | yes   |       |

Tools vs Platform

## Spring Add-Ons

  - [FeaturePlacer](Map_Making:_Feature_Placer "wikilink")
  - [Spring Features
    V1.0](http://springfiles.com/spring/tools/spring-features)
  - [Nobiax DNTS pack for
    Spring](http://imolarpg.dyndns.org/stuff/nobiax_spring_dnts/nobiax_spring_dnts.7z)

# Common Problems

## Pink Map

Renaming the SMT file and not defining the new name in mapinfo.lua will
result in a map with a pink texture. Also don't put any spaces in the
name.

## Map doesn't show in spring after compressing with 7zip

The most likely cause is that it was compressed using the solid archive
option.

Add windows and MacOS solutions.

For linux the option `-ms=off` needs to be given on the command line.
eg.

  -
    `7z a -ms=off myarchivename.sd7 dem files I want to archive`

## Flipped Images

Heightmap images compiled into map files are inverted. It is necessary
to use the -i parameter of Mapconv to vertically flip the image so that
it matches the texture.

## smt name defined in smf

The SMT file name is hardcoded in the SMF, and renaming the SMT used to
cause pink map issues, but the SMT can now be manually defined in
mapinfo.lua thereby bypassing the entire issue altogether.

# Map Development Wiki

  - [Mapdev Wiki Guide](Mapdev:WikiGuide "wikilink")

# Deprecated but not Deleted

We plan on integrating any and all useful knowledge from these pages
into the rest of the wiki, they are kept here so that they are not
hidden away.

## Full Guides For Map Making (Outdated)

The guides listed below are outdated and scheduled for archival.

  - [aGorm's map creating Guide](Create_maps "wikilink")
  - [aGorms Ultimate Map Making
    Guide(unfinished)](Map_Making_Guide "wikilink")
  - [IceXuicks Map creating Guide](IceXuick_Map_Design_Help "wikilink")
  - [Forboding Angel's map creating
    Tutorial](http://springrts.com/phpbb/viewtopic.php?t=3941)
  - [Another tutorial from a designing point of
    view](Maps:Tutorial "wikilink")
  - [A Complete Map Making Tutorial (under
    construction)](A_Complete_Map_Making_Tutorial "wikilink")
  - [Runecrafter's Map Tutorial](Runecrafter "wikilink")
  - [Beherith's map creating tutorial using the World in Conflict map
    editor](http://springrts.com/phpbb/viewtopic.php?f=13&t=15390)

## Specific Guides (Extremely Outdated\!)

The linked pages below are scheduled for archival.

  - [Spring Map Definition(smd) reference](Maps:SMD "wikilink")
  - [Everything about Compiling your map](Maps:Compiling "wikilink")
  - [Some things about map balance](MapsBalance "wikilink")
  - [Map sizes in pixels](MapSizes "wikilink") and memory information
    about map sizes
  - [RogerN's height map tutorial](Height_Map_Tutorial "wikilink")
  - [Basic howto: create map texture with
    Povray](Create_map_texture_with_povray "wikilink")

[Spring_Features](Spring_Features "wikilink") is an Archive which
contains Stones, rocks, trees, and can be used for your map.

[Category:Map Dev](Category:Map_Dev "wikilink")