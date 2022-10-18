[Development](Engine_Development "wikilink") \< [Lua
Scripting](Lua_Scripting "wikilink") \<

## Engine Source

If you can understand Lua code well and wish to get the most up to date
info, you can refer to: ,  and

to see how widget/gadget call-ins are distributed, find call-in and
widgetHandler function definitions, see how they are processed and what
values should be returned from some call ins (are these the only files?)

## What is a callin anyway?

Call-ins are calls from the engine, into the gadget or widget script. In
other words, these functions are called when a particular *event*
happens. Some call-in functions can return values to the engine.

### Blocking events with return values

The call-in functions named ***Allow***XXX can block their event by
returning *false*.
For example *AllowUnitTransfer()*
`return true` = allow transfer
`return false` = deny transfer

## Commands, general-purpose:

<font color=#55ee99>Initialize()</font> --\> none.
called when widget/gadget gets (re-)loaded.

<font color=#55ee99>Shutdown()</font> --\> none.

<font color=#55ee99>PlayerChanged</font> --\> (playerID). gadget/widget:
Use this to check whether a player has become spectator for instance.

<font color=#55ee99>LayoutButtons()</font> --\> unknown, please
document.

<font color=#55ee99>ConfigureLayout()</font> --\> "command".

<font color=#55ee99>CommandNotify()</font> --\> "id, params, options",
where id = the CommandID

<font color=#55ee99>KeyPress()</font> --\> "key, mods, isRepeat", where
key = keymap, mods = SHIFT, etc.

<font color=#55ee99>KeyRelease()</font> --\> "key"

<font color=#55ee99>MouseMove()</font> --\> "x, y, dx, dy, button"

<font color=#55ee99>MousePress()</font> --\> "x, y, button"
<font color=#dd9944>button parameter values: left - 1, middle - 2, right
- 3</font>

buttom param removed

<font color=#55ee99>MouseRelease()</font> --\> "x, y, button"
<font color=#dd9944>Please note that in order to have Spring call
MouseRelease, you need to have a MousePress call-in in the same widget
that returns true.</font>

<font color=#55ee99>MouseWheel()</font> --\> "up, value"

<font color=#55ee99>IsAbove()</font> --\> "x, y" where x,y = screen
coordinates.

<font color=#55ee99>GetTooltip()</font> --\> "x, y" where x,y = screen
coordinates. Returns WorldTooltip.

<font color=#55ee99>AddConsoleLine()</font> --\> "msg, priority"

<font color=#55ee99>MapDrawCmd()</font> --\> "playerID, cmdType, px, py,
pz, labeltext"

<font color=#55ee99>AllowCommand()</font> --\> "unitID, unitDefID,
unitTeam, cmdID, cmdParams, cmdOptions, cmdTag, synced"
<font color=#dd9944>Synced only.</font>

<font color=#55ee99>CommandFallback()</font> --\> "unitID, unitDefID,
unitTeam, cmdID, cmdParams, cmdOptions, cmdTag"

<font color=#55ee99>CommandsChanged()</font> --\> unknown (none?)

<font color=#55ee99>AllowUnitCreation()</font> --\> "unitDefID,
builderID, builderTeam, x, y, z, facing"

<font color=#55ee99>AllowUnitTransfer()</font> --\> "unitID, unitDefID,
oldTeam, newTeam, capture"

<font color=#55ee99>AllowUnitBuildStep()</font> --\> "builderID,
builderTeam, unitID, unitDefID, part"

<font color=#55ee99>AllowFeatureCreation()</font> --\> "featureDefID,
teamID, x, y, z"

<font color=#55ee99>AllowFeatureBuildStep()</font> --\> "builderID,
builderTeam, featureID, featureDefID, part"</font>
<font color=#dd9944>Called just before a feature updates its build
percentage. Returns a bool to allow the change.</font>

<font color=#55ee99>AllowResourceLevel()</font> --\> "teamID, res,
level"

<font color=#55ee99>AllowResourceTransfer()</font> --\> "teamID, res,
level"</font>

<font color=#55ee99>Update()</font> --\> "dt"
<font color=#dd9944>called every screenframe. dt is the time since the
last screenframe</font>

<font color=#55ee99>DefaultCommand()</font> --\> "type,id"
<font color=#dd9944>can return an [CMD](Lua_CMDs "wikilink") to change
cursor and command. </font>

<font color=#55ee99>AllowDirectUnitControl(unitID, unitDefID, unitTeam,
playerID) </font> -\> allowFpsControl
*return true* allows fps mode, *return false* blocks it.

## Unit-Specific:

<font color=#55ee99>UnitPreDamaged()</font> --\> "unitID, unitDefID,
unitTeam, damage, paralyzer, weaponDefID, attackerID, attackerDefID,
attackerTeam" <span class="warning">(prior to 94.0)</span>

<font color=#55ee99>UnitPreDamaged()</font> --\> "unitID, unitDefID,
unitTeam, damage, paralyzer, weaponDefID, projectileID, attackerID,
attackerDefID, attackerTeam" <span class="warning">(as of 94.0)</span>

<font color=#55ee99>UnitDamaged()</font> --\> "unitID, unitDefID,
unitTeam, damage, paralyzer, weaponDefID, projectileID, attackerID,
attackerDefID, attackerTeam" <span class="warning">(as of 95.0)</span>
<font color=#dd9944>Can overwrite the taken damage by returning a new
number value.
As of 88.0 for both UnitDamaged and UnitPreDamaged:

`    weaponDefID -1 --> debris collision`
`    weaponDefID -2 --> ground collision`
`    weaponDefID -3 --> object collision`
`    weaponDefID -4 --> fire damage`
`    weaponDefID -5 --> water damage`
`    weaponDefID -6 --> kill damage`
`    weaponDefID -7 --> crush damage`

As of 96.0 {Unit,Feature}{Pre}Damaged events receive the 'attacker' ID
when object is crushed</font>

<font color=#55ee99>UnitExperience()</font> --\> "unitID, unitDefID,
unitTeam, experience, oldExperience"
<font color=#dd9944>Spring.SetExperienceGrade must be called first to
determine how often it is called</font>

<font color=#55ee99>UnitCreated()</font> --\> "unitID, unitDefID,
teamID, builderID"
<font color=#dd9944>Unit started being built (it's in wireframe
mode)</font>

<font color=#55ee99>UnitFinished()</font> --\> "unitID, unitDefID,
teamID"

<font color=#55ee99>UnitFromFactory()</font> --\> "unitID, unitDefID,
unitTeam, factID, factDefID, userOrders"

<font color=#55ee99>UnitDestroyed()</font> --\> "unitID, unitDefID,
teamID, attackerID, attackerDefID, attackerTeamID"

<font color=#55ee99>UnitTaken()</font> --\> "unitID, unitDefID,
unitTeam, newTeam"
<font color=#dd9944>Unit still belongs to old team</font>

<font color=#55ee99>UnitGiven()</font> --\> "unitID, unitDefID,
unitTeam, oldTeam"
<font color=#dd9944>Unit now belongs to new team</font>

<font color=#55ee99>UnitIdle()</font> --\> "unitID, unitDefID, teamID"
<font color=#dd9944>No commands in this unit's queue. Beware, might be
fired while 'guarding'.</font>

<font color=#55ee99>UnitCommand()</font> --\> "unitID, unitDefID,
unitTeam, cmdID, cmdOpts, cmdParams, cmdTag"
<span class="warning">(cmdTag only available from version 95.0)</span>

<font color=#55ee99>UnitSeismicPing()</font> --\> "x, y, z, strength"

<font color=#55ee99>UnitEnteredRadar()</font> --\> "unitID, unitTeam"

<font color=#55ee99>UnitEnteredLos()</font> --\> "unitID, teamID"

<font color=#55ee99>UnitLeftRadar()</font> --\> "unitID, unitTeam"

<font color=#55ee99>UnitLeftLos()</font> --\> "unitID, unitDefID,
teamID"

<font color=#55ee99>UnitLoaded()</font> --\> "unitID, unitDefID,
unitTeam, transportID, transportTeam"

<font color=#55ee99>UnitUnloaded()</font> --\> "unitID, unitDefID,
teamID, transportID"

<font color=#55ee99>UnitCloaked()</font> --\> "unitID, unitDefID,
teamID"

<font color=#55ee99>UnitDecloaked)</font>--\> "unitID, unitDefID,
teamID"

<font color=#55ee99>UnitMoveFailed()</font> --\> "unitID, unitDefID,
unitTeam"
<font color=#dd9944>Only called for unitDefIDs registered via
[Script.SetWatchUnit](Lua_System#Synced "wikilink") since 85.0</font>

<font color=#55ee99>StockpileChanged()</font> --\> "unitID, unitDefID,
unitTeam, weaponNum, oldCount, newCount"

<font color=#55ee99>UnitEnteredWater()</font> --\> "unitID, unitDefID,
teamID" <span class="warning">(as of 95.0)</span>

<font color=#55ee99>UnitEnteredAir()</font> --\> "unitID, unitDefID,
teamID" <span class="warning">(as of 95.0)</span>

<font color=#55ee99>UnitLeftWater()</font> --\> "unitID, unitDefID,
teamID" <span class="warning">(as of 95.0)</span>

<font color=#55ee99>UnitLeftAir()</font> --\> "unitID, unitDefID,
teamID" <span class="warning">(as of 95.0)</span>

<font color=#55ee99>ShieldPreDamaged()</font> --\> "proID,
shieldEmitterWeaponNum, shieldCarrierUnitID, boolBounceProjectile,
beamEmitterWaponNumber, beamCarrierUnitID, startx, starty, startz, hitx,
hity, hitz"

<font color=#55ee99>UnitUnitCollision(colliderID, collideeID)</font> --
needs SetWatchUnit enabled for both parties

<font color=#55ee99>AllowWeaponTargetCheck(attackerID,
attackerWeaponNum, attackerWeaponDefID)</font>
<font color=#dd9944>Only called for weaponDefIDs registered via
[Script.SetWatchWeapon](Lua_System#Synced "wikilink") since 92.0</font>

<font color=#55ee99>AllowWeaponTarget(attackerID, targetID,
attackerWeaponNum, attackerWeaponDefID, defaultPriority)</font>

`--> return "targetAllowed, targetPriority"`

<span class="warning">defaultPriority new in 89.0</span>
<font color=#dd9944>Only called for weaponDefIDs registered via
[Script.SetWatchWeapon](Lua_System#Synced "wikilink") since 92.0</font>

<font color=#55ee99>DrawShield(number unitID, number weaponID)</font>
--\> boolean

*true* (\<-?) skips Spring's own drawing of shield <weaponID> owned by
unit <unitID>

[maybe new
in 86.0+](https://github.com/spring/spring/commit/7bbfd9464d4f74c12163ea0740c8c60d1ba978f1)

## Feature-Specific:

<font color=#55ee99>FeatureCreated()</font> --\> "featureID, allyTeam"

<font color=#55ee99>FeatureDestroyed()</font> --\> "featureID, allyTeam"

<font color=#55ee99>TerraformComplete()</font> --\> "unitID, unitDefID,
unitTeam, buildUnitID, buildUnitDefID, buildUnitTeam"

<font color=#55ee99>UnitCmdDone()</font> --\> "unitID, unitDefID,
unitTeam, cmdID, cmdTag, cmdParams, cmdOptions"
<span class="warning">cmdParams and cmdOptions are only available from
version 95.0</span>

<font color=#55ee99>UnitFeatureCollision(colliderID, collideeID,
crushKilled)</font> -- needs SetWatchUnit for first and SetWatchFeature
for second party

<font color=#55ee99>FeatureDamaged()</font> --\> "featureID,
featureDefID, featureTeam, damage, weaponDefID, projectileID,
attackerID, attackerDefID, attackerTeam"

<font color=#55ee99>FeaturePreDamaged()</font> --\> "featureID,
featureDefID, featureTeam, damage, weaponDefID, projectileID,
attackerID, attackerDefID, attackerTeam"

`--> return newDamage, impulseMult (=0)`

## Drawing:

Inside these functions, you can use the [Lua OpenGL
Api](Lua_OpenGL_Api "wikilink") to draw graphics.

  - <font color=#55ee99>DrawGenesis()</font> --\> none. Don't render
    here.

`Spring draws the sky, the map, some water types, and unit selection.`

  - <font color=#55ee99>DrawWorldPreUnit()</font> --\> none.

`Spring draws units, features, some water types, cloaked units, and the sun.`

  - <font color=#55ee99>DrawWorld()</font> --\> none.

`Spring draws command queues, 'map stuff', and map marks.`

Each unit might also have a DrawUnit call, [enabled
here.](Lua_UnitRendering "wikilink")

<font color=#55ee99>DrawUnit(unitID,DrawMode)</font>
With enum DrawMode {
notDrawing = 0,
normalDraw = 1,
shadowDraw = 2,
reflectionDraw = 3,
refractionDraw = 4
};

<font color=#55ee99>DrawFeature(featureID, DrawMode)</font>
<font color=#55ee99>DrawShield(unitID, weaponID, DrawMode)</font>
<font color=#55ee99>DrawProjectile(projectileID, DrawMode)</font>
<font color=#55ee99>DrawScreenEffects()</font> --\> "vsx, vsy" where
vsx, vsy are screen coords.

<font color=#55ee99>DrawScreen()</font> --\> none.

<font color=#55ee99>DrawInMiniMap()</font> --\> "sx, sy" where sx,sy are
values relative to the minimap's position and scale.

<font color=#55ee99>DrawWorldShadow()</font> --\> none.

<font color=#55ee99>DrawWorldReflection()</font> --\> none.

<font color=#55ee99>DrawWorldRefraction()</font> --\> none.

<font color=#55ee99>DrawLoadScreen()</font> --\> none.

Only available to LuaIntro, draws custom load screens.

## Game Events:

<font color=#55ee99>GameID()</font> --\> "gameID"

<font color=#55ee99>Explosion()</font> --\> "weaponID, px, py, pz,
ownerID"
<font color=#dd9944>Only called for weaponDefIDs registered via
Script.SetWatchWeapon</font>
return true to hide the weapon's CEG

<font color=#55ee99>ShockFront()</font> --\> "power, dx, dy, dz"
<span class="warning">Not yet implemented\!</span>

<font color=#55ee99>GameFrame()</font> --\> "frameNum"

<font color=#55ee99>CobCallback()</font> --\> unknown, marked FIXME.

<font color=#55ee99>GroupChanged()</font> --\> "groupID" where groupID
is the value of Group whose table value changed.

<font color=#55ee99>WorldTooltip()</font> --\> "ttType, data1, data2,
data3" special, should be documented in detail.
<span class="warning">Not yet implemented\!</span>

<font color=#55ee99>GamePreload()</font> --\> none.

<font color=#55ee99>GameStart()</font> --\> none.

<font color=#55ee99>GameProgress()</font> --\> "serverFrameNum" ( called
every 60 frames, calculating delta between GameFrame and GameProgress
can give an ETA about catching up with simulation
)<span class="warning"> Not yet implemented\!</span>

<font color=#55ee99>GameOver()</font> --\> "\[ \[1\] = allyTeamID1,
\[2\] = allyTeamID2, ... \]", a list of winning allyteams, if empty the
game result was undecided ( like when dropping from an host
)<span class="warning"> Will return nil in pre 0.83.x</span>

<font color=#55ee99>TeamDied()</font> --\> "TeamID" where TeamID = the
team that has been eliminated.

<font color=#55ee99>AllowStartPosition()</font> --\>

`  number clampedPos.x, number clampedPos.y, number clampedPos.z,`
`  number playerID,`
`  number readyState,`
`  number rawPickPos.x, number rawPickPos.y, number rawPickPos.z`

FIXME: apparently the above is incorrect and parameters are
AllowStartPosition(playerID, teamID, readyState, cx, cy, cz, rx, ry, rz)

clampedPos = coordinates clamped into startbox, rawPickPos = where
player tried to start

the default 'failed to choose' start-position is now just (0,0,0), not
(0,-500,0)

readyState can be any one of:

`   PLAYER_RDYSTATE_UPDATED = 0 -- player picked a position`
`   PLAYER_RDYSTATE_READIED = 1 -- player clicked ready`
`   PLAYER_RDYSTATE_FORCED = 2 -- game was force-started (player did not click ready)`
`   PLAYER_RDYSTATE_FAILED = 3`

<font color=#55ee99>GameSetup()</font> --\> string "state", boolean
"ready", table "playerStates"
return success, newReady

<font color=#55ee99>GamePaused()</font> --\> "playerID, paused"

<font color=#55ee99>PlayerAdded()</font> --\> "playerID"

<font color=#55ee99>PlayerRemoved()</font> --\> "playerID, reason"

## Projectiles:

<font color=#55ee99>ProjectileCreated()</font> --\> "proID, proOwnerID,
weaponDefID"
<font color=#dd9944>Only called for weaponDefIDs registered via
Script.SetWatchWeapon</font>

<font color=#55ee99>ProjectileDestroyed()</font> --\> "proID"
<font color=#dd9944>Only called for weaponDefIDs registered via
Script.SetWatchWeapon</font>

<font color=#55ee99>AllowWeaponInterceptTarget</font> --\> "number
interceptorUnitID, number interceptorWeaponID, number
targetProjectileID" returns boolean
<font color=#dd9944>Only called for weaponDefIDs registered via
Script.SetWatchWeapon</font>

[Category:Deprecated](Category:Deprecated "wikilink")