This page should only be used when dealing with old maps. new maps use
[mapinfo.lua](Map_Making:mapinfo.lua "wikilink")

# Spring Map Definition (smd) Reference

variables are organised as such:

## Source

The engine source code which reads this file from the map is viewable
here:

  -
  -
# General Formatting

  - All lines must end in a semicolon.
  - Sections begin with a keyword wrapped in square brackets, and are
    wrapped in curly brackets
  - Blank lines are allowed
  - Comments are preceded by // anything following a comment marker is
    ignored
  - Whitespace is ignored so you can tabulate your SMD to help the
    overall readability, and to show where sections begin and end.
  - The names are not case sensitive

<code>

    // Example (this is a comment)
    [MAP]
    {
       ...
       // this is a comment
       [subsection]
       {
          ...
          ThisIsAValue = something;
          AnotherValue = somethingelse; // another comment
          ...
       }
       ...
    }

</code>

# Sections

## MAP

The map section describes the basic options of the map. <code>

    [MAP]
    {
       // properties
       Description = "mountainous whatever";
       AutoShowMetal = 1;
       DefaultOptions = 1;
       DetailTex = detailtex.bmp;
       ExtractorRadius = 400;
       Gravity = 130;
       MapHardness = 100;
       MaxMetal = 0.03;
       TidalStrength = 20;
       voidwater = 0;
       notdeformable = 0;
       SpecularTex = speculartex.tga;
       SplatDistrTex = splatdist.tga;
       SplatDetailTex = splattex.tga;
       GrassBladeTex = grassbladetex.tga;
       GrassShadingTex = grassshading.bmp;

       // subsections
       [SMF]
       {
          ...
       }
       [ATMOSPHERE]
       {
          ...
       }
       [WATER]
       {
          ...
       }
       [LIGHT]
       {
          ...
       }
       [TEAMx]
       {
          ...
       }
       [TERRAINTYPEx]
       {
          ...
       }
       [GRASS]
       {
          ...
       }
       [SPLATS]
       {
          ...
       }
    }

</code>

## SMF

<code>

    [MAP]
    {
       ...
       [SMF]
       {
          MinHeight = -100;
          MaxHeight = 100;
       }
       ...
    }

</code>

## ATMOSPHERE

<code>

    [MAP]
    {
       ...
       [ATMOSPHERE]
       {
          CloudColor = 0.9 0.9 0.9;
          CloudDensity = 0.25;
          FogColor = 0.7 0.7 0.8;
          FogStart = 0.48;
          MinWind = 1;
          MaxWind = 25;
          SkyBox = nebulus.dds;
          SkyColor = 0.1 0.15 0.7;
          SunColor = 1.0 1.0 1.0;
       }
       ...
    }

</code>

## LIGHT

<code>

    [MAP]
    {
       ...
       [LIGHT]
       {
          GroundAmbientColor=0.6 0.6 0.6;
          GroundSunColor=0.9 0.9 0.9;
          GroundShadowDensity=0.6;
          GroundSpecularColor=0 0 0;
          UnitAmbientColor=0.6 0.6 0.6;
          UnitSunColor=0.93 0.93 0.93;
          UnitShadowDensity=0.8;
          UnitSpecularColor=0 0 0;
          SunDir=2 1 1;
       }
       ...
    }

</code>

## WATER

<code>

    [MAP]
    {
       ...
       [WATER]
       {
          // basic options
          WaterSurfaceColor=0.3 0.3 0.4;
          WaterBaseColor=0.4 0.6 0.8;
          WaterAbsorb=0.004 0.004 0.002;
          WaterMinColor=0.1 0.1 0.3;
          WaterPlaneColor= 0.1 0.1 0.3;
          WaterDamage=0;

          // bump mapped Water Settings
          WaterSurfaceAlpha = 0.55;
          WaterDiffuseColor = 0.55 0.4 0.3;
          WaterSpecularColor = 0.55 0.4 0.3;
          WaterSpecularPower = 2.0;
          WaterSpecularFactor = 0.3;
          WaterAmbientFactor = 1.3;
          WaterDiffuseFactor = 0.3;
          WaterFresnelMin = 0.3;
          WaterFresnelMax = 0.8;
          WaterFresnelPower = 4;
          WaterReflectionDistortion = 0.1;
          WaterBlurBase = 2;
          WaterBlurExponent = 2;
          WaterPerlinStartFreq = 8;
          WaterPerlinLacunarity = 3;
          WaterPerlinAmplitude= 0.9
       }
       ...
    }

</code>

## TEAMx

Is used to describe the starting positions of the players. <code>

    [MAP]
    {
       ...
       [TEAM0]
       {
          StartPosX=730;
          StartPosZ=821;
       }
       [TEAM1]
       {
          ...
       }
       [TEAMn]
       {
           ...
       }
       ...
    }

</code>

## TERRAINTYPEx

Used to define different terrain types that exist on the map. The value
starts at 0 and goes on for as many terrain types as you have, where X
is the type number. Which terrain type goes where on the map is
determined by the typemap when compiling the map. For example, if the
typemap has an area of red 128, then the corresponding terraintype tag
is \[TERRAINTYPE128\] <code>

    [MAP]
    {
       ...
       [TERRAINTYPE0]
       {
          name = my terrain type;
          hardness = 1;
          recievetracks = 0;
          tankmovespeed = 1;
          kbotmovespeed = 1;
          hovermovespeed = 1;
          shipmovespeed = 1;
       }
       [TERRAINTYPE1]
       {
          ...
       }
       [TERRAINTYPEn]
       {
          ...
       }
       ...
    }

</code>

## GRASS

<code>

    [MAP]
    {
       ...
       [GRASS]
       {
          GrassBladeWaveScale = 1.0;
          GrassBladeWidth = 0.32;
          GrassBladeHeight = 4;
          GrassBladeAngle = 1.57;
       }
       ...
    }

</code>

## SPLATS

<code>

    [MAP]
    {
       ...
       [SPLATS]
       {
          SplatTexScales = 1.0 1.0 1.0 1.0;
          SplatTexMults = 1.0 1.0 1.0 1.0;
       }
       ...
    }

</code>

[Category:Map Dev](Category:Map_Dev "wikilink")