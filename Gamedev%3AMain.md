[Development](Engine_Development "wikilink") \<

# Game Development

This information is meant to help newcomers learn how to develop their
own games for the Spring Engine. If you are interested in creating maps
for Spring, see [Mapdev:Main](Mapdev:Main "wikilink").

# Templates & Examples

  - [SpringABC](Gamedev:SpringABC "wikilink") - A hierarchical set of
    empty template games, without examples
  - [Spring Tutorial Game](SpringTutorialGame "wikilink") - A tutorial
    template game with full examples
  - [Public Repos](Gamedev:PublicRepos "wikilink") - Publicly readable
    Spring game code repositories

# Technical Documentation

## GameData

  - [Armordefs.lua](Armordefs.lua "wikilink") - armor classes
  - [Icontypes.lua](Icontypes.lua "wikilink") - strategic unit icons
  - [Modinfo.lua](Modinfo.lua "wikilink") - game identifier file (name,
    version,...)
  - [Modrules.lua](Modrules.lua "wikilink") - Global game variables
  - [Movedefs.lua](Movedefs.lua "wikilink") - MoveClasses for
    pathfinding
  - [Resources.lua](Resources.lua "wikilink") - index file for textures
  - [Sidedata.lua](Sidedata.lua "wikilink") - playable
    factions/races/sides
  - [Sounds.lua](Sounds.lua "wikilink") - index file for sounds
  - [Messages.lua](Messages.lua "wikilink") - Team death messages
    :deprecated

## Definition Files

  - [Gamedev:UnitDefs](Gamedev:UnitDefs "wikilink") - define the
    attributes of units
  - [Gamedev:WeaponDefs](Gamedev:WeaponDefs "wikilink") - define the
    attributes of weapons/projectiles
  - [Gamedev:FeatureDefs](Gamedev:FeatureDefs "wikilink") - define the
    attributes of static map features and wrecks
  - [CEG:Main](CEG:Main "wikilink") Particle effects (explosions etc)

## Lua API & Libraries (excerpt)

  - [Lua API Documentation](Lua_Scripting "wikilink")
  - [Lua Libraries](Lua_Libraries "wikilink")

## Animation of units

Lua Animations (LUS)

  - [Animation-LuaScripting](Animation-LuaScripting "wikilink")
      - [Animation-LuaCallins](Animation-LuaCallins "wikilink")
      - [Animation-LuaCallouts](Animation-LuaCallouts "wikilink")
      - [Animation-CobLuaDifferences](Animation-CobLuaDifferences "wikilink")

COB Animations (Antiquated)

  - [Animation-CobOverview](Animation-CobOverview "wikilink")
      - [Animation-CobAnimation](Animation-CobAnimation "wikilink")

      - [Animation-CobCallins](Animation-CobCallins "wikilink")

      - [Animation-CobConstants](Animation-CobConstants "wikilink")

      - [Animation-CobThreads](Animation-CobThreads "wikilink")

      - [Animation-CobHitByWeaponID](Animation-CobHitByWeaponID "wikilink")

      - [Lua-LuaCOB](Lua-LuaCOB "wikilink") - how to interface COB with
        LUA

      - [Game Development:Calling basic CEGs from
        COB](CEG_For_Units "wikilink")

      -
## Models & Textures

  - [.s3o](About_s3o "wikilink")
  - [Assimp](Assimp "wikilink")
      - [3DModels:AssimpWorkflow](3DModels:AssimpWorkflow "wikilink")
  - [3DModels:Textures](3DModels:Textures "wikilink")
  - [Shaders:CustomUnitShadingFramework](Shaders:CustomUnitShadingFramework "wikilink")
      - [Shaders:PBRShaders](Shaders:PBRShaders "wikilink")

## Misc

  - [Gamedev:DebugDrawModes](Gamedev:DebugDrawModes "wikilink")
  - [Gamedev:Archives](Gamedev:Archives "wikilink") - packing game/map
  - [Gamedev:Buildpics](Gamedev:Buildpics "wikilink")
  - [Gamedev:CollisionVolumes](Gamedev:CollisionVolumes "wikilink")
  - [Gamedev:Glossary](Gamedev:Glossary "wikilink")
  - [Gamedev:MouseCursors](Gamedev:MouseCursors "wikilink")
  - [Gamedev:Sidepics](Gamedev:Sidepics "wikilink")
  - [Gamedev:Structure](Gamedev:Structure "wikilink")
  - [VirtualFileSystem](VirtualFileSystem "wikilink")

# Tools

## In-Game Tools

  - [SpringBoard](http://springboard-core.readthedocs.io/en/latest/) -
    Powerful map and scenario editor
  - [Feature Placer](Map_Making:_Feature_Placer "wikilink") - A Map
    Feature & NPC Unit Placement Tool

## External Tools

  - [Upspring](Upspring "wikilink")
  - [Development
    Tools](Map,_Mod,_And_Unit_Development_Programs "wikilink")

# Engine Related

  - [Download_Testing](Download_Testing "wikilink") - Test the
    compatibility of your game on upcoming versions of the Spring
    engine.

<!-- end list -->

  - [EngineChangelogForContentDevs](EngineChangelogForContentDevs "wikilink")
    - New engine versions sometimes require games to adjust. A list of
    common problems.

<!-- end list -->

  - [EngineSource_for_GameDevs](EngineSource_for_GameDevs "wikilink")
    - Notes about the engine source, from modding point of view.

# Tutorials

## Tips, Tricks & Testing

[These tricks and commands](TestingYourGame "wikilink") are useful for
testing or debugging.

## Game Development Tutorials

  - [The Complete Guide To Making A Spring
    Game](The_Complete_Guide_To_Making_A_Spring_Game "wikilink") - A
    fairly comprehensive getting started tutorial.
  - \[<http://springrts.com/phpbb/viewtopic.php?f=14&t=26409>| Porting
    TA content to Spring\]
  - ~~[Simple Game Tutorial](Simple_Mod_Tutorial "wikilink")~~ - needs
    to be updated

## Modelling Tutorials

**Wings3D**

  - [3DModels:Wings3DTutorial](3DModels:Wings3DTutorial "wikilink")
  - [Wings UV Mapping
    Tutorial](http://springrts.com/phpbb/viewtopic.php?t=10612)

**Blender**

  - [Blender Workflow Tutorial](TutorialBlenderWorkFlow "wikilink")

**3DS Max**

  - [Runecrafter's 3DS Max UV Mapping
    Tutorial](http://springrts.com/phpbb/viewtopic.php?t=10503)

## Texturing Tutorials

  - [DDS Textures: How
    To](http://springrts.com/phpbb/viewtopic.php?f=57&t=22392)
  - [Greeble
    Tutorial 1](http://springrts.com/phpbb/viewtopic.php?t=10947)
  - [Greeble
    Tutorial 2](http://springrts.com/phpbb/viewtopic.php?f=9&t=12356)

# Misc

  - [Ren'Py](Ren'Py "wikilink"): a visual novel engine that can be used
    with Spring
  - ~~[Q\&A Site for the Spring
    Engine](http://answers.springlobby.info/)~~ Currently down.

[Category:Game Dev](Category:Game_Dev "wikilink")