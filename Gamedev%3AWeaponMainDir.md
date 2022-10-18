# WeaponMainDir

is a vector showing the direction of the weapon's aiming cone.  is the
size of the aiming cone. With these tags you can limit the firing arc of
weapons.

If you want to precisely choose the WeaponMainDir, you could run
[Upspring](Upspring "wikilink"), create a new piece, move it around
until the line, from the origin, to your piece, is along the line you
want your weapon to fire, then write down the coordinate in
WeaponMainDir. Keep in mind that [Upspring](Upspring "wikilink") inverts
the sign of the x and z axes.

## Example: forward firing gun

For instance, if you want your primary weapon to have a 90Â° fire arc
forward, you'd write:

<code>

    weapons = {
      {
        def = "Flamer",
        mainDir = "0 0 1", -- x:0 y:0 z:1 => that's forward!
        maxAngleDif = 90, -- 90Â° from side to side, or 45Â° from centre to each direction
      },
    }

</code>

## Example: two turrets on the sides of a unit

![Firing_arcs.gif](Firing_arcs.gif "Firing_arcs.gif") This unit that
has one turret at left side and one turret at right side.

Each turret can rotate around 220Â°, a bit more then a semi circle which
would be 180Â° This way each turret can only shot at its side. The
firing arcs overlap at front and back so both turrets can fire there.

To achieve this effect, the [UnitDef's](Gamedev:UnitDefs "wikilink")
weapon section looks like this: <code>

    weapons = {
      {
        def = [[Flamer|Flamer]],
        mainDir = [[1_0_0|1 0 0]],
        maxAngleDif = 220,
      },
      {
        def = [[Flamer|Flamer]],
        mainDir = [[-1_0_0|-1 0 0]],
        maxAngleDif = 220,
      },
    }

</code>

[Category:Game Dev](Category:Game_Dev "wikilink")