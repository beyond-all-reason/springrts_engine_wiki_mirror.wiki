[Development](Engine_Development "wikilink") \< [Lua
Scripting](Lua_Scripting "wikilink") \<

This page is an introduction to using Lua in Spring - it only tries to
answer general questions, for more specific Questions please ask in the
forum.

## Where should I start?

You can start by reading general Lua tutorials
[here](http://lua-users.org/wiki/LuaTutorial).

After that, you could look at the example widget
[here](Lua:Tutorial_GettingStarted "wikilink"), and try to add some
functionality of your own\!

Once you're a pro, have a look at the game repos
[here](https://springrts.com/wiki/Gamedev:PublicRepos), especially their
/luaui/Widgets and /luarules/gadgets dirs.

## Where can I find help?

You can find documentation of Springs Lua API on the
[Lua_Scripting](Lua_Scripting "wikilink") page. Discussion of lua
coding takes place on the
[lobby](https://springrts.com/wiki/Read_Me_First) in \#moddev and \#lua,
and there is also a [Lua
sub-forum](https://springrts.com/phpbb/viewforum.php?f=23).

## How do I open ".lua" files?

Any text editor is enough. On Windows i.e. use
[Notepad++](http://notepad-plus.sourceforge.net/uk/site.htm). There are
also IDEs able to work with Lua, such as Eclipse, if you look for them.

## What is a call-in? And a call-out?

Call-ins are functions defined in your script that Spring calls when a
determined event takes place. For example, the widget:Initialize()
call-in is run by Spring when the widget is loaded. Call-outs are
functions defined in Spring you can run at whichever moment you desire.
For example, when you call Spring.GetUnitTeam(unitID), the engine
returns the teamID of the unit identified by "unitID".

## What is the difference between unsynced and synced lua code?

Synced code is code that runs, identically and at the same time, on
every connected client. In practice, this means code which controls the
game state. Unsynced code is code that will run differently (or maybe
not at all) on each connected client. Typically, this means the user
interface.

For example, lua code to make units explode if they fell down a cliff
would need to be synced. But, code that warned a player when one of
their own units was getting near a cliff edge, would need to be
unsynced.

## What is the difference between LuaUI, LuaRules, widgets and gadgets?

Spring allows various [Lua Environments](Lua:Environments "wikilink"),
each with differing functionality. Inside each Lua environment,
developers can write addons, which are self-contained pieces of code.
There are:

  - <b>LuaUI</b>: Used for unsynced GUI related code. Addons in here are
    often called widgets. Clients can (if the game permits it) control
    which widgets are running. Widgets contain only unsynced code. They
    can be bundled inside the game, or loaded from the users
    "Spring/LuaUI/Wigets" directory.
  - <b>LuaRules</b>: Addons in here are often called gadgets. Clients
    cannot choose which gadgets run. Gadgets can include both synced and
    unsynced code, and must be bundled inside the game.

Intended for mappers, there is also LuaGaia, which behaves like LuaRules
but is separated from it. To see which of the lua environoments has
access to which data/functionality, see
[Lua:Environments\#Interfaces](Lua:Environments#Interfaces "wikilink")
and [Lua:Callins](Lua:Callins "wikilink").

## What can't Lua do in the current version of Spring?

Springs Lua interface is very powerful. To work out if some idea is
possible you need to ask

  - When do I need the engine to tell me something has happened? Check
    against [Callins](Lua:Callins "wikilink").
  - What information will I need to know about the game state? Check
    against [Lua_SyncedRead](Lua_SyncedRead "wikilink") (synced) and
    [Lua_UnsyncedRead](Lua_UnsyncedRead "wikilink") (unsynced).
  - What do I then need to do about it? Check against
    [Lua_SyncedCtrl](Lua_SyncedCtrl "wikilink") (synced)
    and[Lua_UnsyncedCtrl](Lua_UnsyncedCtrl "wikilink") (unsynced).

Sometimes you need special functionality, like disk access or OpenGL
calls, in which case check against
[Interfaces](Lua_Scripting#Interfaces "wikilink").

For completeness, some examples of things you (currently) can't do:

  - control the ground LOS - but you can set the los status of units\!
  - add custom parameters to CEG definitions.

## Complex Lifecycles

Due to the complexity of the simulation, spring scripts are burdened
with the curse of complex lifecyles very similar to
<https://en.wikipedia.org/wiki/Object_lifetime> in programing.

This means, you can not rely on any information about the simulation
being valid after as little as 1 frame has passed. Units may have been
captured, destroyed or created in this time. Terrain may have been
altered.

People usually combat this by creating large amounts of protective
boiler plate, checking if a unit still exists, is still on the same
team, etc. every time a unitscript, gadget or widget wakes up.

## Where can I find/edit examples?

You can find some easy example widgets
[here](Lua:Tutorial_GettingStarted "wikilink"). The best source of more
complicated examples is inside games themselves, in the LuaUI/Widgets
and Luarules/gadgets directories. See
[Gamedev:PublicRepos](Gamedev:PublicRepos "wikilink") for a list of
repositories.

To make your own widgets, simply place individual .lua files into your
Spring/LuaUI/Widgets dir (create the dir if it is not present.
Case-sensitive\!\!\!). Game repositories can be checked out into a
folder named "SomeAwesomeGame.sdd", placed in your "/Spring/games" dir;
this shoudl give a local copy of the game, recognized by Spring, where
you can edit files. Make sure to check the licenses before doing this\!

## Can I reload a script without restarting Spring?

Yes, you can type "/luaui reload" to reload widgets, and if you have
"cheats" enabled you can also "/luarules reload" to reload gadgets.

## Why does the print function seem to do nothing?

Its output is displayed in stdout. If you have no easy way to see it,
you can Spring.Echo("some text") which prints to the ingame chat and
infolog.txt.

[Category: Lua](Category:_Lua "wikilink")