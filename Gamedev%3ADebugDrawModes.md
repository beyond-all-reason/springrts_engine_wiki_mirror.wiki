# Debug Drawing Modes

Spring has several drawing modes which are useful for debugging and
performance checking. They are listed below by [UI
commands](UI_commands "wikilink") with their default key binding.

## /Debug (alt+b)

![Debug.jpg](Debug.jpg "Debug.jpg") Draws a toggleable list of engine
functions and a breakdown of how much time is spent computing them. When
toggled on a line graph is drawn to illustrate the change in performance
over time.

Since 97.0 there is a new **Frame Grapher** visualisation which shows
how the last half-second was spent:

  - Green are video frames
  - Red are simframes
  - Blue is swapBuffer (gpu/vsync)
  - Pink is lua gc



## /DebugColVol (alt+v)

![DebugColVol.jpg](DebugColVol.jpg "DebugColVol.jpg") Draws unit and
feature [collision volumes](Gamedev:CollisionVolumes "wikilink") as
purple meshes. When hit by a weapon the meshes turn red. Since 99.0
weapon debug spheres are also drawn in this mode for the
[AimFromWeapon()](Animation-LuaCallins#Weapons "wikilink") position,
[QueryWeapon()](Animation-LuaCallins#Weapons "wikilink") (muzzle)
position and unit target position. Shields spheres are drawn in blue.
Weapon 'Query' points are in red, orange if aiming. Weapon 'AimFrom'
points are in yellow. The unit centre is in magenta, and if it is
different the target point of the unit is in red.

## /DebugPath (alt+p)

![DebugPath_Close.jpg](DebugPath_Close.jpg
"DebugPath_Close.jpg")![DebugPath_Far.jpg](DebugPath_Far.jpg
"DebugPath_Far.jpg")

Draws pathfinder routes, colour coded by accuracy.

  - Red is the most finely computed pathing
  - Green is intermediate paths
  - Blue is least accurate long range path



## /DebugTraceRay

It is meant for debugging trajectories of ballistic projectiles.
[Currently broken
in 98.0](https://springrts.com/mantis/view.php?id=4664)



## /DebugDrawAI

![DebugDrawAI_E232AI.jpg](DebugDrawAI_E232AI.jpg
"DebugDrawAI_E232AI.jpg") This mode is toggled through the engine but is
up to the native AI to implement itself. The image shows how
[E232AI](AI:Skirmish:List "wikilink") implements a real-time threatmap
rendering and a real-time performance profiler.

[Category: Game Dev](Category:_Game_Dev "wikilink")