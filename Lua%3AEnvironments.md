## Environments

Here is an exhaustive list of the different lua environments within
Spring, roughly in execution order as a game is loaded.

### LuaMenu

Source:

Introduced in 104.0, a stripped down environment that starts before the
game is loaded and persists through reload.

### LuaParser

Source:

Minimal environment used to parse and load definition files.

### LuaIntro

Source:

Introduced in 95.0, to allow visual customisation of the loading
process.

### LuaRules (synced)

Source:

Source:

The main environment for synced game-controlling mechanics ("gadgets").

### LuaRules (unsynced)

Source:

Source:

The main environment for unsynced game effects, rendering, UI etc.
("gadgets")

### LuaGaia (synced)

Source:

As LuaRules (synced) but for maps.

### LuaGaia (unsynced)

Source:

As LuaRules (unsynced) but for maps.

### LuaUI

The main environment for toggleable UI elements and controls
("widgets").

## Interfaces

The following table demonstrates which interfaces are available to each
environment.

<table>
<tbody>
<tr class="odd">
<td></td>
<td style="text-align: center;"><p>LuaMenu</p></td>
<td style="text-align: center;"><p>LuaIntro</p></td>
<td style="text-align: center;"><p>LuaParser</p></td>
<td style="text-align: center;"><p>LuaRules/Gaia<br />
<font style="font-size:80%">(synced)</font></p></td>
<td style="text-align: center;"><p>LuaRules/Gaia<br />
<font style="font-size:80%">(unsynced)</font></p></td>
<td style="text-align: center;"><p>LuaUI</p></td>
</tr>
<tr class="even">
<td><p><a href="Lua_ConstGame" title="wikilink">Lua_ConstGame</a></p></td>
<td style="text-align: center;"><p>-</p></td>
<td style="text-align: center;"><p>+</p></td>
<td style="text-align: center;"><p>-</p></td>
<td style="text-align: center;"><p>+</p></td>
<td style="text-align: center;"><p>+</p></td>
<td style="text-align: center;"><p>+</p></td>
</tr>
<tr class="odd">
<td><p><a href="Lua_ConstEngine" title="wikilink">Lua_ConstEngine</a></p></td>
<td style="text-align: center;"><p>+</p></td>
<td style="text-align: center;"><p>+</p></td>
<td style="text-align: center;"><p>+</p></td>
<td style="text-align: center;"><p>+</p></td>
<td style="text-align: center;"><p>+</p></td>
<td style="text-align: center;"><p>+</p></td>
</tr>
<tr class="even">
<td><p><a href="Lua_ConstPlatform" title="wikilink">Lua_ConstPlatform</a></p></td>
<td style="text-align: center;"><p>+</p></td>
<td style="text-align: center;"><p>+</p></td>
<td style="text-align: center;"><p>-</p></td>
<td style="text-align: center;"><p>-</p></td>
<td style="text-align: center;"><p>+</p></td>
<td style="text-align: center;"><p>+</p></td>
</tr>
<tr class="odd">
<td><p><a href="Lua_UnitDefs" title="wikilink">Lua_UnitDefs</a></p></td>
<td style="text-align: center;"><p>-</p></td>
<td style="text-align: center;"><p>-</p></td>
<td style="text-align: center;"><p>-</p></td>
<td style="text-align: center;"><p>+</p></td>
<td style="text-align: center;"><p>+</p></td>
<td style="text-align: center;"><p>+</p></td>
</tr>
<tr class="even">
<td><p><a href="Lua_WeaponDefs" title="wikilink">Lua_WeaponDefs</a></p></td>
<td style="text-align: center;"><p>-</p></td>
<td style="text-align: center;"><p>-</p></td>
<td style="text-align: center;"><p>-</p></td>
<td style="text-align: center;"><p>+</p></td>
<td style="text-align: center;"><p>+</p></td>
<td style="text-align: center;"><p>+</p></td>
</tr>
<tr class="odd">
<td><p><a href="Lua_FeatureDefs" title="wikilink">Lua_FeatureDefs</a></p></td>
<td style="text-align: center;"><p>-</p></td>
<td style="text-align: center;"><p>-</p></td>
<td style="text-align: center;"><p>-</p></td>
<td style="text-align: center;"><p>+</p></td>
<td style="text-align: center;"><p>+</p></td>
<td style="text-align: center;"><p>+</p></td>
</tr>
<tr class="even">
<td><p><a href="Lua_ConstCOB" title="wikilink">Lua_ConstCOB</a></p></td>
<td style="text-align: center;"><p>-</p></td>
<td style="text-align: center;"><p>-</p></td>
<td style="text-align: center;"><p>-</p></td>
<td style="text-align: center;"><p>+</p></td>
<td style="text-align: center;"><p>-</p></td>
<td style="text-align: center;"><p>-</p></td>
</tr>
<tr class="odd">
<td><p><a href="Lua_CMDs" title="wikilink">Lua_CMDs</a></p></td>
<td style="text-align: center;"><p>-</p></td>
<td style="text-align: center;"><p>+</p></td>
<td style="text-align: center;"><p>-</p></td>
<td style="text-align: center;"><p>+</p></td>
<td style="text-align: center;"><p>+</p></td>
<td style="text-align: center;"><p>+</p></td>
</tr>
<tr class="even">
<td><p><a href="Lua_UnsyncedRead" title="wikilink">Lua_UnsyncedRead</a></p></td>
<td style="text-align: center;"><p>+***</p></td>
<td style="text-align: center;"><p>+***</p></td>
<td style="text-align: center;"><p>-</p></td>
<td style="text-align: center;"><p>-</p></td>
<td style="text-align: center;"><p>+</p></td>
<td style="text-align: center;"><p>+</p></td>
</tr>
<tr class="odd">
<td><p><a href="Lua_UnsyncedCtrl" title="wikilink">Lua_UnsyncedCtrl</a></p></td>
<td style="text-align: center;"><p>+***</p></td>
<td style="text-align: center;"><p>+***</p></td>
<td style="text-align: center;"><p>-</p></td>
<td style="text-align: center;"><p>+</p></td>
<td style="text-align: center;"><p>+</p></td>
<td style="text-align: center;"><p>+</p></td>
</tr>
<tr class="even">
<td><p><a href="Lua_SyncedRead" title="wikilink">Lua_SyncedRead</a></p></td>
<td style="text-align: center;"><p>-</p></td>
<td style="text-align: center;"><p>+***</p></td>
<td style="text-align: center;"><p>-</p></td>
<td style="text-align: center;"><p>+</p></td>
<td style="text-align: center;"><p>+</p></td>
<td style="text-align: center;"><p>+**</p></td>
</tr>
<tr class="odd">
<td><p><a href="Lua_SyncedCtrl" title="wikilink">Lua_SyncedCtrl</a></p></td>
<td style="text-align: center;"><p>-</p></td>
<td style="text-align: center;"><p>-</p></td>
<td style="text-align: center;"><p>-</p></td>
<td style="text-align: center;"><p>+</p></td>
<td style="text-align: center;"><p>-</p></td>
<td style="text-align: center;"><p>-</p></td>
</tr>
<tr class="even">
<td><p><a href="Lua_MoveCtrl" title="wikilink">Lua_MoveCtrl</a></p></td>
<td style="text-align: center;"><p>-</p></td>
<td style="text-align: center;"><p>-</p></td>
<td style="text-align: center;"><p>-</p></td>
<td style="text-align: center;"><p>+</p></td>
<td style="text-align: center;"><p>-</p></td>
<td style="text-align: center;"><p>-</p></td>
</tr>
<tr class="odd">
<td><p><a href="Lua_PathFinder" title="wikilink">Lua_PathFinder</a></p></td>
<td style="text-align: center;"><p>-</p></td>
<td style="text-align: center;"><p>-</p></td>
<td style="text-align: center;"><p>-</p></td>
<td style="text-align: center;"><p>+</p></td>
<td style="text-align: center;"><p>+</p></td>
<td style="text-align: center;"><p>+</p></td>
</tr>
<tr class="even">
<td><p><a href="Lua_OpenGL_Api" title="wikilink">Lua_OpenGL_Api</a></p></td>
<td style="text-align: center;"><p>+***</p></td>
<td style="text-align: center;"><p>+***</p></td>
<td style="text-align: center;"><p>-</p></td>
<td style="text-align: center;"><p>-</p></td>
<td style="text-align: center;"><p>+</p></td>
<td style="text-align: center;"><p>+</p></td>
</tr>
<tr class="odd">
<td><p><a href="Lua_GLSL_Api" title="wikilink">Lua_GLSL_Api</a></p></td>
<td style="text-align: center;"><p>+***</p></td>
<td style="text-align: center;"><p>+***</p></td>
<td style="text-align: center;"><p>-</p></td>
<td style="text-align: center;"><p>-</p></td>
<td style="text-align: center;"><p>+</p></td>
<td style="text-align: center;"><p>+</p></td>
</tr>
<tr class="even">
<td><p><a href="Lua_FBO_and_RBO" title="wikilink">Lua_FBO_and_RBO</a></p></td>
<td style="text-align: center;"><p>+</p></td>
<td style="text-align: center;"><p>+</p></td>
<td style="text-align: center;"><p>-</p></td>
<td style="text-align: center;"><p>-</p></td>
<td style="text-align: center;"><p>+</p></td>
<td style="text-align: center;"><p>+</p></td>
</tr>
<tr class="odd">
<td><p><a href="Lua_UnitRendering" title="wikilink">Lua_UnitRendering</a></p></td>
<td style="text-align: center;"><p>-</p></td>
<td style="text-align: center;"><p>-</p></td>
<td style="text-align: center;"><p>-</p></td>
<td style="text-align: center;"><p>-</p></td>
<td style="text-align: center;"><p>+</p></td>
<td style="text-align: center;"><p>-</p></td>
</tr>
<tr class="even">
<td><p><a href="Lua_Fonts" title="wikilink">Lua_Fonts</a></p></td>
<td style="text-align: center;"><p>+</p></td>
<td style="text-align: center;"><p>+</p></td>
<td style="text-align: center;"><p>-</p></td>
<td style="text-align: center;"><p>-</p></td>
<td style="text-align: center;"><p>+</p></td>
<td style="text-align: center;"><p>+</p></td>
</tr>
<tr class="odd">
<td><p><a href="Lua_ConstGL" title="wikilink">Lua_ConstGL</a></p></td>
<td style="text-align: center;"><p>+</p></td>
<td style="text-align: center;"><p>+</p></td>
<td style="text-align: center;"><p>-</p></td>
<td style="text-align: center;"><p>-</p></td>
<td style="text-align: center;"><p>+</p></td>
<td style="text-align: center;"><p>+</p></td>
</tr>
<tr class="even">
<td><p><a href="Lua_VFS" title="wikilink">Lua_VFS</a></p></td>
<td style="text-align: center;"><p>+</p></td>
<td style="text-align: center;"><p>+</p></td>
<td style="text-align: center;"><p>+</p></td>
<td style="text-align: center;"><p>+*</p></td>
<td style="text-align: center;"><p>+</p></td>
<td style="text-align: center;"><p>+</p></td>
</tr>
<tr class="odd">
<td><p><a href="Lua_Scream" title="wikilink">Lua_Scream</a></p></td>
<td style="text-align: center;"><p>+</p></td>
<td style="text-align: center;"><p>+</p></td>
<td style="text-align: center;"><p>-</p></td>
<td style="text-align: center;"><p>-</p></td>
<td style="text-align: center;"><p>+</p></td>
<td style="text-align: center;"><p>+</p></td>
</tr>
<tr class="even">
<td><p><a href="Lua_BitOps" title="wikilink">Lua_BitOps</a></p></td>
<td style="text-align: center;"><p>-</p></td>
<td style="text-align: center;"><p>-</p></td>
<td style="text-align: center;"><p>-</p></td>
<td style="text-align: center;"><p>+</p></td>
<td style="text-align: center;"><p>+</p></td>
<td style="text-align: center;"><p>+</p></td>
</tr>
<tr class="odd">
<td><p><a href="Lua_MathExtra" title="wikilink">Lua_MathExtra</a></p></td>
<td style="text-align: center;"><p>-</p></td>
<td style="text-align: center;"><p>-</p></td>
<td style="text-align: center;"><p>-</p></td>
<td style="text-align: center;"><p>+</p></td>
<td style="text-align: center;"><p>+</p></td>
<td style="text-align: center;"><p>+</p></td>
</tr>
<tr class="even">
<td><p><a href="Lua_Socket" title="wikilink">Lua_Socket</a></p></td>
<td style="text-align: center;"><p>+</p></td>
<td style="text-align: center;"><p>-</p></td>
<td style="text-align: center;"><p>-</p></td>
<td style="text-align: center;"><p>-</p></td>
<td style="text-align: center;"><p>-</p></td>
<td style="text-align: center;"><p>+</p></td>
</tr>
</tbody>
</table>

|        |                                                          |
| :----: | :------------------------------------------------------- |
|   \*   | only VFS.ZIP_ONLY                                       |
|  \*\*  | with special LOS handling and decoy unit handling        |
| \*\*\* | stripped down environment with certain functions removed |

[Category:Lua](Category:Lua "wikilink")