[Development](Gamedev:Main "wikilink") \<
[Gamedev:Main](Gamedev:Main "wikilink") \<

## Location

UnitDef files are .lua files stored in the `Units/` directory of a
Spring Game.

## Purpose

UnitDef files have one purpose; to define the properties of units. They
are the main description file for what attributes your unit should have
and how it should behave.

## Source

The engine source code which loads the tags from these files is viewable
here:

  -
The engine source which reads the [\#sounds](#sounds "wikilink")
subtable can be found here:

  -
## Data Types

## Details

There follows a comprehensive (certain deprecated tags are not present)
list of the tags available, their data type, default value and a brief
description of what they do. Bear in mind that the source code linked
above is the ultimate reference when dealing with these tags.

In lua tables keys (i.e. the tags) should be lower case, here they are
represented in camelCase for readability. In your files you may use the
`lowerkeys` function on your final table to ensure the keys are properly
cased.

It is usual to name the returned UnitDef table the internal `unitName`
desired for the unit.

### General

### Resources

### Sensors

#### Cloaking

For units with :

### Commands

#### Builder Commands

### Builder

### Movement & Placement

### Flanking

### Aircraft

#### Advanced Air Tags

The following set of tags are not well understood and using non-default
values can lead to undesired flight behaviours.


#### Flares

The following set of tags are rarely used and are hardcoded to only work
vs. missile weapons. The texture is hardcoded to be
`flareprojectiletexture` defined in
[Resources.lua](Resources.lua "wikilink").


### Transports

### Categories

### Decals

### Collision Volumes

For a deeper explanation of these tags, see
[Gamedev:CollisionVolumes](Gamedev:CollisionVolumes "wikilink"). Note
that all collision checks first do a pre-check with the unit *radius*
before doing the colvol checks. Ergo the unit *radius* must be larger or
equal to the colvol\!

The following three tags can instead be replaced with a
[\#collisionVolume](#collisionVolume "wikilink") subtable:

The following tags have now been removed from the engine:

### Selection Volumes

Introduced in 104.0, units may now have custom selection volumes in
exactly the same way as collision volumes were already defined.

The following three tags can instead be replaced with a
[\#selectionVolume](#selectionVolume "wikilink") subtable:

### Attack Behaviours

### Other

## Sub Tables

### collisionVolume

The `collisionVolume` subtable of a UnitDef replaces the older
individual ,  and  tags.

### selectionVolume

The `selectionVolume` subtable of a UnitDef can replace the individual ,
 and  tags.

### weapons

The `weapons` subtable of a UnitDef tells Spring which weapons the unit
has. It is a simple array (number indexed table) of `weaponName`s (not
the human readable `name`\!).

The following additional tags are associated with this subtable:

### buildOptions

The `buildOptions` subtable of a UnitDef tells Spring which other units
the unit can build (in the case of a builder) or produce (in the case of
a factory). It is a simple array (number indexed table) of `unitName`s
(not the human readable \!).

There are no additional tags specific to this subtable.

### SFXTypes

The `SFXTypes` subtable of a UnitDef tells Spring which
[CEG](CEG "wikilink") effects are associated with the unit. It consists
of two further subtables, with no additional tags specific to them.

#### explosionGenerators

The `explosionGenerators` subtable of `SFXTypes` tells Spring which
[CEGs](CEG "wikilink") the unit's script can call, via the `EmitSFX()`
callout (See
[Animation-LuaCallouts\#Effects](Animation-LuaCallouts#Effects "wikilink")).
It is a simple array (number indexed table) of CEG names, prefaced by
the string `"custom:"`.

#### pieceExplosionGenerators

The `pieceExplosionGenerators` subtable of `SFXTypes` tells Spring which
[CEGs](CEG "wikilink") the unit's script can pick at random to attach to
a flying unit piece, created from the `Explode()` callout (See
[Animation-LuaCallouts\#Effects](Animation-LuaCallouts#Effects "wikilink")).
It is a simple array (number indexed table) of CEG names, with no
prefix.

Forum thread (with examples):

### sounds

The `sounds` subtable of a UnitDef tells Spring which sound files to
play when the unit triggers various events.

Files are assumed to be in the `Sounds/` directory; accepted formats are
.wav and .ogg, the former being assumed if no extension is given.

Sounds can be defined in one of three ways:

1.  Each event can be used as though it were a `string` tag referring to
    the filename.
2.  Each event can be the name of a subtable, which is a simple array
    containing the filenames. One sound is picked at random from the
    list each time the event occurs.
3.  Each event can be the name of a subtable, which is a simple array
    containing further tables, which contain the following tags:

Spring checks any referenced sound filename to see if a SoundItem has
been created, which allows greater control over how it is played (See
[Sounds.lua](Sounds.lua "wikilink")).

#### sounds Example

For clarification, here is an example of all three methods:

<code>

    sounds = {
      -- Method 1
      ok = 'oksound', -- .wav appended
      -- Method 2
      arrived = {
        'arrived1.wav',
        'arrived2.wav',
      },
      -- Method 3
      select = {
        { file = 'selsound1.ogg', volume = 2.0 },
        { file = 'selsound2.ogg', volume = 2.5 },
      },
    }

</code>

#### sounds Events

The events called by the engine are as follows:

### customParams

The `customParams` subtable of a UnitDef allows the game designer to
give their units custom attributes, which can then be accessed via lua
gadgets and widgets. It is a map (key-value pair indexed table) of
strings. When accessing these attributes in lua the strings can be
turned back into numbers, bools or even tables. This gives great control
to game designers to essentially implement their own behaviour tags.

There are no additional tags specific to this subtable

## Examples

MC:L implements OO with inheritance (base classes in
[unitdefs_pre.lua](http://sourceforge.net/p/mwspring/code/HEAD/tree/Gamedata/unitdefs_pre.lua#l36))

[Category: Game Dev](Category:_Game_Dev "wikilink")