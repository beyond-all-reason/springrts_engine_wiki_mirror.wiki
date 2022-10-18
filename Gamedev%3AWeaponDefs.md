[Development](Gamedev:Main "wikilink") \<
[Gamedev:Main](Gamedev:Main "wikilink") \<

## Location

WeaponDef files are .lua files stored in the `Weapons/` directory of a
Spring Game. Alternatively they can be integrated into
[UnitDefs](Gamedev:UnitDefs "wikilink").

## Purpose

WeaponDef files have one purpose; to define the properties of weapons.
They are the main description file for what attributes your weapon
should have and how it should behave. Since version 100.0, Spring will
record a warning whenever it finds an unknown tag.

## Source

The engine source code which loads the tags from these files is viewable
here:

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

It is usual to name the returned WeaponDef table the internal
`weaponName` desired for the weapon.

### Common

The following tags are common to all or at least a majority of
**WeaponTypes**, depending on the tag.

#### General

The possible values are:

  - [AircraftBomb](#AircraftBomb "wikilink")
  - [BeamLaser](#BeamLaser "wikilink")
  - [Cannon](#Cannon "wikilink")
  - [Dgun](#DGun "wikilink")
  - [EmgCannon](#EmgCannon "wikilink")
  - [Flame](#Flame "wikilink")
  - [LaserCannon](#LaserCannon "wikilink")
  - [LightningCanon](#LightningCannon "wikilink")
  - [Melee](#Melee "wikilink")
  - [MissileLauncher](#MissileLauncher "wikilink")
  - [Rifle](#Rifle "wikilink")
  - [Shield](#Shield_\(WeaponType\) "wikilink")
  - [StarburstLauncher](#StarburstLauncher "wikilink")
  - [TorpedoLauncher](#TorpedoLauncher "wikilink")

#### Collision & Avoidance

#### Targeting & Accuracy

#### Bouncing

#### Area Of Effect, Impulse & Cratering

#### Bursts

#### Paralyzing

#### Dynamic Damage

The following set of tags allow for a weapon's damage potential to vary
with the distance to its target.

#### Sounds

#### Visuals

### AircraftBomb

Drops a ballistic projectile at the same movement vector as the unit
itself. Intended only for aircraft. Visually drawn as a billboarded
sprite as used by the [\#Cannon](#Cannon "wikilink"), but more commonly
used with a 3D model.

There are no tags specific to this **WeaponType**

#### AircraftBomb Visuals

When not using a , the AircraftBomb is the same as [\#Cannon
Visuals](#Cannon_Visuals "wikilink").

### BeamLaser

An instant-hit weapon which spawns a beam and does a portion of its
total damage each frame. Cannot be [script
emitted](Animation-LuaCallouts#Effects "wikilink") if it has a  longer
than one frame. Visually drawn as a [Star
Trek](http://en.wikipedia.org/wiki/Star_Trek) Phaser-style laser weapon.
The  tag allows changing the visual effect of the laser, such as using a
tileable, scrolling texture without changing the behaviour.

#### BeamLaser Visuals

See also  and .

### Cannon

The default **WeaponType**. Fires a ballistic projectile, for the best
result (without under/overshooting) the  should be set so as to give an
elevation of 45Â° when firing at the maximum . Substituting the angle
into the [trajectory
equation](http://en.wikipedia.org/wiki/Trajectory#Range_and_height) and
rearranging, we get: <code>

    weaponVelocity = âˆš(range * g)

</code> where `g` is the map gravity, usually around `120` for most
Spring maps (You can use the  tag if you want to be exact). Visually
drawn as a billboarded sprite or 3D model.

#### Cannon Visuals

### DGun

Fires a line-of-sight or ballistic projectile (selected via the  tag).
Visually represented by a fireball effect that cannot be customised,
however it can be replaced by a 3D model. The name and visual effect are
[OTAisms](OTAism "wikilink").

### EmgCannon

A line-of-sight weapon. Visually drawn as a billboarded sprite very
similar to that of the [\#Cannon](#Cannon "wikilink"), however not as
customisable, or a 3D model. The name is another
[OTAism](OTAism "wikilink").

There are no tags specific to this **WeaponType**.

### Flame

A line-of-sight weapon intended for use as a flamethrower or similar.
Visually drawn as a stream of textured particles, the colour of which
can be controlled very precisely using the  tag (see
[CColorMap](CColorMap "wikilink")).

#### Flame Visuals

See also .

### LaserCannon

A particularly versatile line-of-sight weapon. Visually drawn like a
[Star Wars](http://en.wikipedia.org/wiki/Star_Wars) Blaster-style laser
weapon, or a 3D model.

#### LaserCannon Visuals

### LightningCannon

An instant-hit weapon similar to the
[\#BeamLaser](#BeamLaser "wikilink"), but which does all its damage at
once. Visually drawn like [Star
Wars](http://en.wikipedia.org/wiki/Star_Wars) 'Force Lightning' or [CnC:
Red Alert](http://en.wikipedia.org/wiki/Command_%26_Conquer:_Red_Alert)
[Tesla Coil](http://en.wikipedia.org/wiki/Tesla_coil) weapons, the
effect is not very customisable.

There are no tags specific to this **WeaponType**.

### Melee

A weapon that always damages the target, no ifs or buts; unsurprisingly
intended for use as a close quarters
['melee'](http://en.wikipedia.org/wiki/Melee#Use_in_gaming) weapon. It
does not fire a projectile and does not care about the line of fire.

There are no tags specific to this **WeaponType**.

### MissileLauncher

A versatile weapon which can optionally track targets and accelerate
from a low initial velocity. It can also use  to have the shot arc
similar to a ballistic projectile. Visually represented by a 3D model,
with an optional .

#### MissileLauncher Visuals

A note about the missile exhaust flare: the size of the flare is
determined by the model radius. The emit position of the flare is at
(0,0,-radius) so the model may need careful adjustment to get the flare
looking right.

### Rifle

An instant hit weapon which does all its damage at once. Visually
represented by a hardcoded tracer, firing and hitting effects. Rarely
used.

There are no tags specific to this **WeaponType**.

### Shield (WeaponType)

As the name suggests, not a weapon but a defensive shield. Can absorb or
deflect () projectiles. Individual weapons can be set to be intercepted
or not by the shield using a
[bitmask](http://en.wikipedia.org/wiki/Mask_\(computing\)) (see [Shield
Interception Tag Use](Shield_Interception_Tag_Use "wikilink")). Visually
represented as a translucent sphere, with control over colour and
texture; by default the shield is invisible ().

See the [\#shield](#shield "wikilink") sub-table section for other tags
specific to this type.

### StarburstLauncher

Fires a projectile that rises vertically for  seconds, then turns
towards its target. It can optionally track targets and accelerate from
a low initial velocity. Before spring 92.0 was the only weapon that can
be  and act as an . Visually represented by a 3D model, with an optional
.

### TorpedoLauncher

Fires a projectile that will behave ballistically out of water and like
a missile in water. Usually used with  so they can fire underwater and
target underwater units. An aircraft carrying a
[\#TorpedoLauncher](#TorpedoLauncher "wikilink") is a special case, the
weapon turns into an [\#AircraftBomb](#AircraftBomb "wikilink")
projectile that will spawn a torpedo projectile on impact with water.
Visually represented by a pointed black cuboid, usually the default
object is replaced by a 3D model.

### NoWeapon

Not actually a **WeaponType**, but an individual weapon requested by
Spring to 'fill in the gaps' if a unit claims to have a weapon which
isn't actually defined. There needs to be only one of these weapons and
it is created by setting  rather than by the  tag.

## Sub Tables

### damage

The damage subtable lists how many hit points the weapon depletes
against each armor class (See
[Armordefs.lua](Armordefs.lua "wikilink")). It is a key-value map of
armor class names and damage values. The special `default` entry is as
the name suggests the default damage applied to any unit which does not
belong to a listed armor class, or to shields.

For example a weapon which deals 100 damage by default but only 50 to
units in the 'tank' armor class:

<code>

    damage = {
        default = 100,
        tank = 50,
    }

</code>

### shield

The preferred way to create a shield or repulser is to use the shield
subtable rather than the old shield tags.

The following tags are repulser specific:

The following tags are general behaviour for all shields:

The following tags control the visual aspects of the shield:

### customParams

The `customParams` subtable of a WeaponDef allows the game designer to
give their weapons custom attributes, which can then be accessed via lua
gadgets and widgets. It is a map (key-value pair indexed table) of
strings. When accessing these attributes in lua the strings can be
turned back into numbers, bools or even tables. This gives great control
to game designers to essentially implement their own behaviour tags.

There are no additional tags specific to this subtable

## Examples

Some games may have most WeaponDefs integrated into their
[UnitDefs](Gamedev:UnitDefs#Examples "wikilink").

S44 and MC:L implement an
[OOP](http://en.wikipedia.org/wiki/Object-oriented_programming) paradigm
with
[inheritance](http://en.wikipedia.org/wiki/Inheritance_\(computer_science\)).

[Category: Game Dev](Category:_Game_Dev "wikilink")