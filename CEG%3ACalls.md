# CEG Calls

## Overview

There are four places where you can call a CEG: weapons, COB or LUS unit
scripts, flying piece projectiles and synced Lua gadgets.

## Weapon CEGs

There are three weapon tags that can spawn CEGs:

  - \- Spawns the CEG every frame at the weapon projectile's position
    and direction.

  - \- Spawns the CEG when the weapon hits its target.

  - \- For bouncing weapons only. Spawns the CEG when the weapon
    bounces.

## Calling CEGs from unit scripts

Calling a CEG from unit scripts requires two steps. First, in the unit's
definition, you need to **define the order of the effects:**

For a .fbi unitdef use: <code>

    [sfxtypes] {
      explosiongenerator0 = custom:ExplosionGeneratorName0;
      explosiongenerator1 = custom:ExplosionGeneratorName1;
      //and so on...
    }

</code>

For a .lua unitdef use:

<code>

    sfxtypes = {
      explosiongenerators = {
        "custom:ExplosionGeneratorName0",
        "custom:ExplosionGeneratorName1",
        --and so on...
      },
    },

</code> (See
[Gamedev:UnitDefs\#SFXTypes](Gamedev:UnitDefs#SFXTypes "wikilink"))

### COB

To actually generate the explosion in a COB, you need to call
[emit-sfx](Animation-CobConstants#emit-sfx "wikilink"):

<code>

    emit-sfx 1024 + ceg_num from pieceName;

</code>

Where ceg_num is the number of the explosion generator in the unit
definition (the first one is 0, the next is 1, and so on). The CEG will
have the position and direction of the piece you emit it from. For
syntactic sugar you can use:

<code>

    #define MY_FIRST_AWESOME_CEG 1024 + 0
    emit-sfx MY_FIRST_AWESOME_CEG from pieceName;

</code>

In a COB script, you can call:

<code>

    set CEG_DAMAGE damage_value

</code>

Any `emit-sfx` instructions will then use that value for the "damage"
(use the '['d' operator](CEG:Operators#Damage_.28.27d.27.29 "wikilink")
to access this value).

### LUS

In a Lua unit script you generate the explosion using
[Spring.UnitScript.EmitSfx](Animation-LuaCallouts#Effects "wikilink")
e.g.:

<code>

    EmitSfx(pieceName, SFX.CEG + ceg_num)

</code>

Where ceg_num is the number of the explosion generator in the unit
definition as before.

## Piece Projectiles

CEGs can be attached to piece projectiles which are created when a unit
script calls [explode](Animation-CobConstants#explode "wikilink") (COB)
or [Explode](Animation-LuaCallouts#Effects "wikilink") (lua) with an
argument of `COB.FALL`. See
[Gamedev:UnitDefs\#pieceExplosionGenerators](Gamedev:UnitDefs#pieceExplosionGenerators "wikilink").

## Synced Lua Gadget CEGs

The only method that lets you directly call a CEG by name, anywhere on
the map. See [Spring.SpawnCEG](Lua_SyncedCtrl#Other "wikilink"). Note
that the damage parameter does not apply damage, but is used to set the
['d' operator](CEG:Operators#Damage_.28.27d.27.29 "wikilink").

[Category:CEG](Category:CEG "wikilink")