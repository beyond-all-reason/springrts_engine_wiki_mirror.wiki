[category:Balanced
Annihilation](category:Balanced_Annihilation "wikilink") **[\<--Back to
Balanced Annihilation](Balanced_Annihilation "wikilink")**

## Chat, Cheats, and Text Commands

Pressing ENTER will bring up a "say:" prompt which you can use to
communicate with other players or issue "Text Commands".
\-To send a message to all who are connected, type your message and
press ENTER.
\-To send a message only to your allies, preface your message with
"a:".
\-To send a message to any spectators, type "s:"
\-To send a message to a certain player, type "/w <playername>"
Press ENTER to send it. There are also keybindings for all/ally/spec
chat messaging:

`Enter -> send to `<send type>

`Ctrl+Enter -> send to All (and sets `<send type>` to all)`

`Alt+Enter -> send to Allies (and sets `<send type>` to allies)`

`Shift+Enter -> send to Spectators (and sets `<send type>` to spectators)`

To enter a Text Command, simply type the command and press ENTER.

### Basic Text Commands

<table border="3" cellpadding="2" cellspacing="0">

<tr>

<th>

Command

</th>

<th>

Effect

</th>

</tr>

<tr>

<td>

/info \#

</td>

<td>

Shows you what colour each player is, its CPU usage percentage and their
ping delay in the bottom right corner of the screen. This is on by
default. Arguments:

1.  Sorts by allies
2.  Sorts by TeamID
3.  Sorts by name
4.  Sorts by CPU Usage
5.  Sorts by Ping

</td>

</tr>

<tr>

<td>

/clock

</td>

<td>

Shows you the elapsed game time in minutes and seconds in the upper
right corner of the screen. This is on by default.

</td>

</tr>

<tr>

<td>

/fps

</td>

<td>

Shows FPS counter in the upper right corner of the screen.

</td>

</tr>

<tr>

<td>

/gameinfo

</td>

<td>

Shows game information. Game version, actual game speed, commander ends,
gravity, tidal, min wind, max wind, map size, map name and mod name.

</td>

</tr>

<tr>

<td>

/kick <name>

</td>

<td>

Kicks a player, only works for hosts.

</td>

</tr>

<tr>

<td>

/kickbynum \#

</td>

<td>

Kicks a player, only works for hosts.

</td>

</tr>

<tr>

<td>

/take

</td>

<td>

Places all allied units that are owned by players who have lost
connection to the server under your control. It is generally considered
polite to consult with any still-connected allies before doing this. In
a Commander Dies, Game Ends game, a player only loses once they have
lost *all* their Commanders, and this mechanism will give them a second
one.

</td>

</tr>

<tr>

<td>

/setmaxspeed \#

</td>

<td>

Changes the maximum speed multiplier (default is 3.0)

</td>

</tr>

<tr>

<td>

/setminspeed \#

</td>

<td>

Changes the minimum speed multiplier (default is 0.3)

</td>

</tr>

<tr>

<td>

/spectator

</td>

<td>

Resigns from the game and goes to spectator mode.

</td>

</tr>

<tr>

<td>

/nospectatorchat \[0|1\]

</td>

<td>

Toggles spectator chat on/off, optional true/false parameters can be put
in the end, for example: ".nospectatorchat 1", otherwise it will toggle
it on/off. Only works for hosts.

</td>

</tr>

</table>

### Cheat Codes

<table border="3" cellpadding="2" cellspacing="0">

<tr>

<th>

Cheat Command

</th>

<th>

Effect

</th>

</tr>

<tr>

<td>

**/cheat**

</td>

<td>

**enable cheats - Cheats don't work in multiplayer until the host types
this**

</td>

</tr>

<tr>

<td>

/nocost

</td>

<td>

Insta-build; everything is built immediatly. (doesn't work on things
already under construction, only on new ones)

</td>

</tr>

<tr>

<td>

/team \#

</td>

<td>

Change player

</td>

</tr>

<tr>

<td>

/give \[amount\] <unitName> \[team\] @x,y,z

</td>

<td>

Place 1 or specified number of specified unit. Valid units are the
internal names of units as specified in the unit definition. Use the
"all" switch to get ALL the units in the current mod. Putting a number
after the unit name will give those units to the specified team. some
examples:

  - /give ARMCOM - gives you one ARMCOM
  - /give 10 CORKROG 3 - gives team 3 10 CORKROGs
  - /give all - gives one of every unit available

</td>

</tr>

<tr>

<td>

/atm

</td>

<td>

gain 1000 extra energy and metal.

</td>

</tr>

<tr>

<td>

/godmode \[0|1\]

</td>

<td>

If set to 1, everybody (including specs) can control and view all units.

</td>

</tr>

</table>

### Graphic Settings

<table border="3" cellpadding="2" cellspacing="0">

<tr>

<th>

Command

</th>

<th>

Effect

</th>

</tr>

<tr>

<td>

/advshading \[0|1\]

</td>

<td>

Disables/enables advanced shading (reflective units, more?).

</td>

</tr>

<tr>

<td>

/grounddecals \[0|1\]

</td>

<td>

Disables/enables ground decals (immune to tab complete?).

</td>

</tr>

<tr>

<td>

/maxparticles \#

</td>

<td>

Sets maximum amount of particles. Accepted values are between 1000 and
20000.

</td>

</tr>

<tr>

<td>

/shadows \[0|1\] \#

</td>

<td>

Sets shadows to on or off, supports a second argument for shadow quality
(1024, 2048, 4096 or 8192). Note that shadows are a massive performance
hit

</td>

</tr>

<tr>

<td>

/vsync \[0|1\]

</td>

<td>

Disables/enables vsync.

</td>

</tr>

<tr>

<td>

/water \#

</td>

<td>

Sets water quality:

0.  Basic water, no performance hit.
1.  Reflective, Pretty, not a too large performance hit.
2.  Dynamic, Very pretty, MASSIVE performance hit and buggy on some
    hardware.
3.  Reflective + Refractive, Prettier than reflective and pretty much
    the same performance hit, slightly buggy on some hardware.
4.  Bump-mapped water, very low impact like basic water, very pretty and
    realistic at average ranges. Has shore waves and some basic effects
    for impacts/movement through the water.

</td>

</tr>

</table>

### Misc

<table border="3" cellpadding="2" cellspacing="0">

<tr>

<th>

Command

</th>

<th>

Effect

</th>

</tr>

<tr>

<td>

/cmdcolors <filename>

</td>

<td>

Loads specified cmdcolors.txt.

</td>

</tr>

<tr>

<td>

/ctrlpanel <filename>

</td>

<td>

Loads specified ctrlpanel.txt

</td>

</tr>

<tr>

<td>

/luaui

</td>

<td>

Access LuaUI commands provided by widgets. Use /luaui reload if LuaUI
crashes. You can also use disable/enable arguments.

</td>

</tr>

<tr>

<td>

/echo <text>

</td>

<td>

Prints a message to the console.

</td>

</tr>

<tr>

<td>

/say <text>

</td>

<td>

Specifies that you want to say something to the other players, useful
for telling them how to do something with a / command without running it
yourself. For example /say /luaui reload.

</td>

</tr>

<tr>

<td>

/specfullview \#

</td>

<td>

Sets spectator viewing and selection options:

0.  No special abilities.
1.  view-all.
2.  select-all.
3.  view-all and select-all.

</td>

</tr>

<tr>

<td>

/volume \#

</td>

<td>

Sets volume, accepted values are between 0 and 1.

</td>

</tr>

</table>

### Keybindings

<table border="3" cellpadding="2" cellspacing="0">

<tr>

<th>

Command

</th>

<th>

Effect

</th>

</tr>

<tr>

<td>

/bind <keyset> <action>

</td>

<td>

Binds a key or key combination.

</td>

</tr>

<tr>

<td>

/unbind <keyset> <action>

</td>

<td>

Unbinds a key or key combination.

</td>

</tr>

<tr>

<td>

/unbindaction <action>

</td>

<td>

Unbinds all keybinds that uses <action>.

</td>

</tr>

<tr>

<td>

/unbindkeyset <keyset>

</td>

<td>

Unbinds all bindings that uses <keyset>.

</td>

</tr>

<tr>

<td>

/unbindall

</td>

<td>

Unbinds all keys except the chat keybinding.

</td>

</tr>

<tr>

<td>

/keysym <name> <keycode>

</td>

<td>

Adds a custom key symbol, The defaults can not be overridden. Name must
start with a letter, and only contain letters, numbers, and '_'

</td>

</tr>

<tr>

<td>

/keyset <name> <keyset>

</td>

<td>

Specifies a named keyset. Name must start with a letter, and only
contain letters, numbers, and '_'. Named keysets may be accessed by
prepending the '&' character to the name.

</td>

</tr>

<tr>

<td>

/fakemeta <keysym>

</td>

<td>

Assigns an auxiliary key for the meta modifier ("space" is a good
choice. Use fakemeta none to disable this feature

</td>

</tr>

</table>

**[\<--Back to Balanced
Annihilation](Balanced_Annihilation "wikilink")**