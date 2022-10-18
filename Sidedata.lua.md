## Location

`sidedata.lua` is a file in the `Gamedata/` directory of a Spring Game.

## Purpose

This file defines the playable factions/races/sides in a game. (ie ARM &
CORE, Terran, Protoss, USA, Bananas,...)

## Source

The engine source code which parses the data from this file is viewable
here:

  -
## Details

Each faction can have two properties:
\* `name` (displayed in lobby)
\*`startUnit` (must be read by [a gadget to actually spawn the start
unit](http://springrts.com/phpbb/viewtopic.php?f=67&t=21883&p=417021))
These values are available to lua via `Spring.GetSideData` (See
[Lua_SyncedRead](Lua_SyncedRead#Sides.2FFactions "wikilink")): <code>

    local sideName, startUnit = Spring.GetSideData(sideID)

</code>

## Example

### Single Faction

<code>

    local sideData = {
      {
        name = 'AwesomeDudes',
        startunit = 'awesomedudebase',
      },
    }
    return sideData

</code>

### Multiple Factions

<code>

    local sideData = {
      {
        name = 'NKG',
        startunit = 'bflagship2',
      },
      {
        name = 'Drone',
        startunit = 'kdroneengineer',
      },
      ...
    }
    return sideData

</code>

## Faction Icons

Faction icons are not defined in this file but just read from the
`Sidepics/` directory.

<span class="note">(NB: Some widgets, such as advanced playerlist, may
complain about missing faction icon if they are not present)</span>

Can be .bmp and maybe other formats. Filename is same as Faction name ie
for above examples: `AwesomeDudes.bmp NKG.bmp Drone.bmp`

[Category:gamedata](Category:gamedata "wikilink")