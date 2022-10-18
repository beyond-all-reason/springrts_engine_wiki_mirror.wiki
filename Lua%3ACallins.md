# Lua Callins

This page is future looking to unified widget/gadget (aka "addon")
handler, which may yet be some way off, c.f. the
[changelog](https://github.com/spring/spring/blob/ebb704e008f6ea645947d07be1cfcc272af0428f/doc/changelog.txt#L71).

Related Sourcecode :
[<https://github.com/spring/spring/rts/Lua/LuaHandle.cpp>](https://github.com/spring/spring/blob/d9b3927a528a876b9ab4042771e82b050267572a/rts/Lua/LuaHandle.cpp)

For now, to use these addons in a widget, replace addon with widget and,
for a gadget, replace addon with gadget. For example, <code>

```
    function widget:UnitCreated(unitID, unitDefID, unitTeam, builderID)
        ...
    end
```

</code>

Some functions may differ between (synced) gadget and widgets; those are
in the
[\#Synced_-_Unsynced_Shared](#Synced_-_Unsynced_Shared "wikilink")
section. Essentially the reason is that all information should be
available to synced (game logic controlling) gadgets, but restricted to
unsynced gadget/widget (e.g. information about an enemy unit only
detected via radar and not yet in LOS). In such cases the full (synced)
param list is documented.

<span style="color: maroon;">**Attention:**</span> some callins will
only work on the unsynced portion of the gadget. Due to the type-unsafe
nature of lua parsing, those callins not firing up might be hard to
trace. This document will be continuously updated to properly alert
about those situations.

## Common

## Unsynced Only

### Input

### Players

### Downloads

### Drawing

### Draw\* Functions

Inside the Draw\* functions, you can use the [Lua OpenGL
Api](Lua_OpenGL_Api "wikilink") to draw graphics.
Avoid doing heavy calculations inside these callins; ideally, do the
calculations elsewhere and use Draw callins only for drawing.

{{LuaCallin |name = DrawGroundPreForward |info = Runs at the start of
the forward pass when a custom map shader has been assigned via
\[\[Lua_UnsyncedCtrl\#Map|

{{LuaCallin |name = DrawGroundPreDeferred |info = Runs at the start of
the deferred pass when a custom map shader has been assigned via
\[\[Lua_UnsyncedCtrl\#Map|

{{LuaCallin |name = DrawGroundPostDeferred |info = This runs at the end
of its respective deferred pass and allows proper frame compositing
(with ground flashes/decals/foliage/etc, which are drawn between it and
[{{name](#API:DrawWorldPreUnit "wikilink")) via
\[\[Lua_OpenGL_Api\#Textures|

{{LuaCallin |name = DrawUnitsPostDeferred |info = Runs at the end of the
unit deferred pass to inform Lua code it should make use of the
textures before another pass overwrites them (and to allow proper
blending with e.g. cloaked objects which are drawn between these events
and [{{name](#API:DrawWorld "wikilink") via
\[\[Lua_OpenGL_Api\#Textures|

{{LuaCallin |name = DrawFeaturesPostDeferred |info = Runs at the end of
the feature deferred pass to inform Lua code it should make use of the
textures before another pass overwrites them (and to allow proper
blending with e.g. cloaked objects which are drawn between these events
and [{{name](#API:DrawWorld "wikilink") via
\[\[Lua_OpenGL_Api\#Textures|

### Custom Object Rendering

For the following calls  can be one of the following, , , , , , and
finally  which was added in 102.0.

## Unsynced Menu Only

## Synced - Unsynced Shared

### Game

### Teams

### Units

### Features

### Projectiles

The following Callins are only called for weaponDefIDs registered via
[Script.SetWatchWeapon](Lua_System#Synced "wikilink").

## Synced Only

### Damage Controllers

For the following callins, in addition to being a regular weapon,  may
be one of the following:

  - \- debris collision, also default of
    [Spring.AddUnitDamage](Lua_SyncedCtrl#Unit_Control "wikilink")

  - \- ground collision

  - \- object collision

  - \- fire damage

  - \- water damage

  - \- kill damage

  - \- crush damage

[Category: Lua](Category:_Lua "wikilink")