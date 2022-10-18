[Wiki](Main_Page "wikilink") \< [Chili](Chili "wikilink") \< Examples Of
Chili

## Chili Widgets

A few small examples of Chili widgets, some of which were used in the
[Chili tutorial](Chili/Chili_Tutorial "wikilink") are the following:

[1. Hello World](Chili:Example_Hello_World "wikilink")

[2. Dynamically update a label](Chili:Example_2 "wikilink")

[3. Command and Build commands in a chili
window](Chili:Example_3 "wikilink")

Some self-contained examples of functional Chili widgets, from real
games:

  - [Quit
    Button](https://github.com/SpringCabal/Gravitas/blob/master/LuaUI/Widgets/ui_quitbutton.lua)
    - a button that quits the game
  - [Replay Speed
    Control](http://imolarpg.dyndns.org/trac/balatest/browser/branches/BAR/luaui/widgets/bgu_replay_speed_control.lua)
    - a panel of pressable buttons to control the speed of watching a
    replay
  - [Player Health
    Bar](https://github.com/SpringCabal/Area-17/blob/master/LuaUI/Widgets/ui_health.lua)
    - a health bar that hovers above a players character (made for an
    rpg/puzzle game)

You can find many more examples, including much more complex ones, in
the games below.

## Chili GUIs

A Chili GUI is typically built out of many different widgets, each of
which uses Chili to create part of the GUI and also the Lua functions to
implement that part of the GUI.

Chili is used by many Spring games, although not all. Newer games often
use Chili, some older games pre-date Chili and use GUIs written directly
in OpenGL. In theory, a game could have a GUI containing some Chili
widgets and some non-Chili widgets, but in practice most games that
adopt Chili make all or almost all of their GUI using Chili.

Games with small examples of Chili GUIs, which are good sources of
simple example widgets, are

  - [Gravitas](https://github.com/SpringCabal/Gravitas/tree/master/LuaUI/Widgets)
  - [Area-17](https://github.com/SpringCabal/Area-17/tree/master/LuaUI/Widgets)

Note that these links are to the LuaUI directory of the game, in which
the gui widgets can usually be found prefixed with `gui_`.

You can find working examples of full scale Chili GUIs in

  - [Zero-K](https://github.com/ZeroK-RTS/Zero-K/tree/master/LuaUI/Widgets)
  - [Evolution
    RTS](https://github.com/EvolutionRTS/Evolution-RTS/tree/master/LuaUI/Widgets_Evo)
    (partially)
  - [BAR](http://imolarpg.dyndns.org/trac/balatest/browser/branches/BAR/luaui/widgets)

and in other games with [Public Repos](Gamedev:PublicRepos "wikilink").
You can see many of these GUIs on the
[Screenshots](Chili:ScreenShots "wikilink") page.

Although there are many Chili widgets that can be used in any game,
there is currently no whole 'game-agnostic' minimal Chili GUI, although
it would be great if someone would make one ;)

[Category:Libraries](Category:Libraries "wikilink")