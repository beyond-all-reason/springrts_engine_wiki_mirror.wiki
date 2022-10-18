## Getting started

### Setup

Lua unit animation is implemented partially in the engine, and partially
in a Lua gadget which is shipped with Spring in
[springcontent.sdz](springcontent.sdz "wikilink"). By default, gadget is
not loaded, so a bit of setup is required to enable Lua unit scripts.
(In some games, gadget is alredy activated, for example in Zero:k)

To enable Lua unit scripts, create a file
*LuaRules/Gadgets/unit_script.lua*, and paste the following into it:

<table>
<tbody>
<tr class="odd">
<td><p><small></p>
<p><code>-- Enables Lua unit scripts by including the gadget from springcontent.sdz</code><br />
<br />
<code>-- Uncomment to override the directory which is scanned for *.lua unit scripts.</code><br />
<code>--UNITSCRIPT_DIR = "scripts/"</code><br />
<br />
<code>return include("LuaGadgets/Gadgets/unit_script.lua")</code></p>
<p></small></p></td>
</tr>
</tbody>
</table>

Also, do check whether your
[*LuaRules/system.lua*](http://github.com/spring/spring/blob/master/installer/builddata/springcontent/LuaGadgets/system.lua)
is up to date, if you copied this verbatim into your game. (Must be from
a later date than 5 september 2009)

Now this is done, you can start putting \*.lua files in your *scripts/*
folder.

### Workflow

Lua has the major advantage over BOS/COB that you do not need to compile
it, which can reduce the time to develop scripts quite a bit.

To save further time, do not restart Spring for each small change.
Simply run Spring in an window so you can easily switch between your
editor and Spring, and use */cheat* and */luarules reload* to reload all
Lua unit scripts.

To be able to use commands above, unzip your game into directory named
"myGame.sdd", then you can directly change lua scripts (animations etc.)
and reload.

Additionally, for Lua unit scripts operating on Assimp models (primarily
.dae and .blend), it is possible to do most of your animating in Blender
using the [blender2lus](https://github.com/Anarchid/blender2lus) export
addon.

### Workflow for animating S3o models in Blender

Anarchids Blendertools can be used to animate (within limits) S3O
models. Here are the steps:

1\. Export your model into Blender.

2\. Restore the Hierarchy in Blender.

<https://blender.stackexchange.com/questions/26108/how-do-i-parent-objects>
(Ctrl + P) is your friend .

3\. If all Pivots are set correctly, create the Animations, one by one.

4\. Export the Animations with Anarchids Skript Export tool.

5\. Open the resulting Animationskript for postprocesing.

6\. Find Move commands like {\['c'\]='move',\['p'\]=LowerJaw,
\['a'\]=x_axis, \['t'\]=-0.000000, \['s'\]=0.012682}, and purge them.
Replace them with todos- you will have to insert them manually later,
with correct axis and values.

7.In the turn commands - exchange the \['a'\]=z_axis with
\['a'\]=y_axisz and the old \['a'\]=y_axis with \['a'\]=z_axis. Here
is a Regex, to make the text-search easier.

{\\\['c'\]='turn',\\\['p'\]=(\[^\\s\]+), \\\['a'\]=z_axis,
\\\['t'\]=\\\*

{\\\['c'\]='turn',\\\['p'\]=(\[^\\s\]+), \\\['a'\]=y_axis,
\\\['t'\]=\\\*

8\. Invert (change the sign) of the y_axis values.

9\. Start the game and call the Animation you want to debug in a Loop.

10\. Congratulations you now have smoothly animated S3o Models.

## Further reading

  - [Stumpy
    tutorial](http://tvo.github.com/spring/2010/04/19/lus-stumpy.html)
  - [Polishing the
    stumpy](http://tvo.github.com/spring/2010/04/26/lus-stumpy-2.html)
  - [Animation-LuaCallins](Animation-LuaCallins "wikilink")
  - [Animation-LuaCallouts](Animation-LuaCallouts "wikilink")
  - [comparing Lua and COB unit
    scripts](Animation-CobLuaDifferences "wikilink")
  - [SpringTutorialGame](SpringTutorialGame "wikilink") contains simple
    examples unit scripts
  - [SpringRtsTutorialAnimDef](SpringRtsTutorialAnimDef "wikilink")
    examples animation scripts

## TODO

  - Conversion tool
  - Performance measurements
  - Link to article in piro's magazine
  - Coordinate system (axis, direction of rotation, picture)

[Category:Animation](Category:Animation "wikilink")