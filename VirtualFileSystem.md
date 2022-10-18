[Development](Engine_Development "wikilink") \<

# VFS

The Virtual File System is an unified layer to access (read-only) the
different archives used at runtime. So you can access map, game & config
files via the same interface.

## Archive Hierarchy

When loading a new archive (sdz, sd7, sdd) it overrides existing file
references in the VFS, so the order archives are loaded is very
important. So here it is (in reverse):

1.  raw file system (only for unsynced data)
2.  map
    1.  map archive itself
    2.  map dependencies
    3.  maphelper.sdz (engine supplied)
3.  game
    1.  game archive itself
    2.  game dependencies
    3.  springcontent.sdz (engine supplied)
        1.  bitmaps.sdz (engine supplied)

(top most are checked first when accessing a file -\> map overrides game
files\!)

## Extra Informations

Spring's VFS is **lowercase** only. Also it is **extremely** recommended
to use linux style path separators, e.g. "foo/bar.txt" and not
"foo\\bar.txt".

# Engine Read Files

The engine access a few files directly, most of them are lua files which
access other files themselves. Here the list of files that must exist in
the VFS (some of them don't have to be in the game/map archive cause
there are fallback solutions in springcontent.sdz & maphelper.sdz):

  - ./
      - anims/
          - [cursornormal.bmp/png](MouseCursors "wikilink")
      - gamedata/
          - [defs.lua](defs.lua "wikilink")
          - [explosions.lua](Explosions.lua "wikilink")
          - [explosion_alias.lua](Explosion_alias.lua "wikilink")
          - [icontypes.lua](Icontypes.lua "wikilink")
          - [messages.lua](Messages.lua "wikilink")
          - [modrules.lua](Modrules.lua "wikilink")
          - [resources.lua](Resources.lua "wikilink")
          - [resources_map.lua](Resources.lua "wikilink")
          - [sidedata.lua](Sidedata.lua "wikilink")
          - [sounds.lua](Sounds.lua "wikilink")
      - luagaia/
          - main.lua
          - draw.lua
      - luarules/
          - main.lua
          - draw.lua
      - luaui/
          - main.lua
      - shaders/
          - ?
      - [luaai.lua](LuaAI.lua "wikilink")
      - [mapinfo.lua](Mapinfo.lua "wikilink")
      - [mapoptions.lua](Mapdev:MapOptions "wikilink")
      - [modinfo.lua](Modinfo.lua "wikilink")
      - [modoptions.lua](Modoptions.lua "wikilink")
      - [validmaps.lua](Validmaps.lua "wikilink")

[Category:Game Dev](Category:Game_Dev "wikilink")