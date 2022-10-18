# Water

The 'water' engine feature can be used for more than just water, it can
be Lava, Slime, and completely invisible for maps in space.

Water is always at zero elevation, the terrain is positioned above and
below the water using the `minHeight` and `maxHeight` values(see
[Mapdev:height](Mapdev:height "wikilink")).

Shading of the water is split into two parts; the surface of the water
and the surface of the ground under the water

Water has five different rendering modes which can be set ingame by the
command:

    /water

0.  basic
1.  reflective
2.  dynamic
3.  reflective\&refractive
4.  bumpmapped

The relevant soure code
[files](https://github.com/spring/spring/tree/bfc21aada48a6a606b039819ba55017fe3d4f29d/rts/Rendering/Env)

# Specifications

Now because of the various graphical modes, and some options being
shared, I've split this into sections.

## Data Types

## Options that are always relevant

    local mapinfo = {
       ...
       tidalStrength = 0,
       voidWater = false,
       ...
       water = {
          damage =  0.0,

          absorb    = {0.0, 0.0, 0.0},
          baseColor = {0.0, 0.0, 0.0},
          minColor  = {0.0, 0.0, 0.0},

          forceRendering = false,

          planeColor = {0.0, 0.4, 0.0},
        },
       ...
    }

The absorb, baseColor and minColor variables are used to alter the
colour of the terrain under the water as defined in a glsl shader, see
[line 163](https://github.com/spring/spring/blob/a71c17d710cc387c484e876971881837ecb0ff10/cont/base/springcontent/shaders/GLSL/SMFFragProg.glsl).

## Basic

<center>

|                                                                                 |
| ------------------------------------------------------------------------------- |
| ![Water_basic_example.jpg](Water_basic_example.jpg "Water_basic_example.jpg") |

Example

</center>

    local mapinfo = {
       ...
       water = {
          repeatX = 0.0,
          repeatY = 0.0,

          --texture = "",
       },
       ...
    }

## Reflective

<center>

<table>
<caption>Example</caption>
<tbody>
<tr class="odd">
<td><p>need to place an image here</p></td>
</tr>
</tbody>
</table>

</center>

    local mapinfo = {
       ...
       water = {
          surfaceColor  = {0.75, 0.8, 0.85},
       },
       ...
    }

?

## Dynamic

<center>

|                                                    |
| -------------------------------------------------- |
| [400px](file:water_dynamic_example.jpg "wikilink") |

Example

</center>

    local mapinfo = {
       ...
       water = {
          surfaceColor  = {0.75, 0.8, 0.85},
          --foamTexture =   "",
       },
       ...
    }

?

## Reflective and Refractive

From what i can tell, this mode is basically the same as the reflective
mode, except that it distorts(refracts the light) of objects under the
surface.

<center>

|                                                       |
| ----------------------------------------------------- |
| [400px](file:water_refractive_example.jpg "wikilink") |

Example

</center>

    local mapinfo = {
       ...
       water = {
          surfaceColor  = {0.75, 0.8, 0.85},
       },
       ...
    }

## Bump Mapped

<center>

<table>
<caption>Example</caption>
<tbody>
<tr class="odd">
<td><p>need to place an image here</p></td>
</tr>
</tbody>
</table>

</center>

    local mapinfo = {
       ...
       water = {
          ambientFactor  = 1.0,
          diffuseFactor  = 1.0,
          specularFactor = 1.0,
          specularPower  = 20.0,



          surfaceColor  = {0.75, 0.8, 0.85},
          surfaceAlpha  = 0.55,
          diffuseColor  = {1.0, 1.0, 1.0},
          specularColor = {0.5, 0.5, 0.5},

          fresnelMin   = 0.2,
          fresnelMax   = 0.8,
          fresnelPower = 4.0,

          reflectionDistortion = 1.0,

          blurBase      = 2.0,
          blurExponent = 1.5,

          perlinStartFreq  =  8.0,
          perlinLacunarity = 3.0,
          perlinAmplitude  =  0.9,
          windSpeed = 1.0, --// does nothing yet

          shoreWaves = true,

          --foamTexture =   "",
          --normalTexture = "",
          --caustics = {
          --   "",
          --   "",
          --},
          numTiles = 1,
          hasWaterPlane = true,

       },
       ...
    }

?

# Forum Discussions

  - [chockolate
    rain](http://springrts.com/phpbb/viewtopic.php?f=13&t=28264) map
    discussion apparrently has soemthing in it i wanted to keep for
    later.. cant remember though...
  - [water height](Water_Height:_Mapconv_vs._Heightmap "wikilink")

[Category:Map Dev](Category:Map_Dev "wikilink")