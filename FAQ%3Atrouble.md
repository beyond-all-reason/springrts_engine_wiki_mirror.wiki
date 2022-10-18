# Troubleshooting

## Network

### My buddy can not connect to a game I've opened. What can we do?

The engine uses UDP port 8452 by default, which can be changed in the
lobby. If you are behind a router, and are having problems hosting, try
forwarding the correct port and also make sure the firewall is not
blocking it. If you do not know what a port or a firewall is, use a
relay host instead: when hosting a game, tick the check-box labeled "Use
relayhost".

### I can not connect to the online lobby server?

See in the [forum](http://springrts.com/phpbb/index.php) if others have
the same problem.

The server might be temporary down for maintenance. Most lobbies should
allow you to connect to a "backup server" or just try again after some
time.

## Graphics

### Map texture repeating across the map in squares

![Screenshot_Spring_Squares_of_Doom.jpg](Screenshot_Spring_Squares_of_Doom.jpg
"Screenshot_Spring_Squares_of_Doom.jpg")

Try adding `UsePBO = 0` to your springsettings.cfg.

### Low fps that get better in metalview (F4)

Try typing into ingame chat:

''/advmapshading 0

/advmodelshading 0''

And/Or add to springsettings.cfg:

''AdvMapShading = 0

AdvUnitShading = 0''

(usually the AdvMapShading part is enough)

### I am having really bad framerates (fps) on my dual core\! What am I doing wrong?

Some of this helped other users:

  - This error is sometimes reported by people having multicore-CPUs. To
    solve this, you could try to restrict it to run on one core. Enable
    "SetCoreAffinity=1" in your [springrc](springrc "wikilink").
  - Installing the latest processor drivers and Windows hotfixes for
    your system may also help.
  - Also try to disabling the "Exhaust" effect on planes could help:
    Press f11 while ingame, disable LUPS and Lups manager (by clicking
    on them to make them turn red)

### How to Alt-Tab out of full-screen on Linux?

Play windowed with */grabinput*, or [use
devilspie](http://springrts.com/phpbb/viewtopic.php?p=449972#p449972).

### I use Linux with Open-Source Gfx drivers, and the map is all white\!

![Whitemap.png](Whitemap.png "Whitemap.png")

Due to patents S3TC texture support is disabled by default. To enable it
you need the tool driconf (note, you no longer require libdxtn):

<code>

    $ sudo apt-get install libgl1-mesa-dev driconf
    $ driconf

</code>

On the "Image Quality" tab activate "Enable S3TC texture compression
even if software support is not available".

Related forum threads:

  - [Spring on Intel or ATI 'open-source'
    drivers](http://springrts.com/phpbb/viewtopic.php?f=20&t=20809)

### It crashes, hangs, ...

Possible fixes are:

  - updating your graphics driver
  - lowering the graphic-settings at SpringSettings
  - disabling graphics effects at SpringSettings

### Spring crashes on my notebook but it has a really nice graphic card\! (or some effects are messed up)

for example air plane trails might look like:

![File:
Bugged_plane_trails_graphics.jpg](_Bugged_plane_trails_graphics.jpg
"File: Bugged_plane_trails_graphics.jpg")

Some notebooks have two graphic cards: One for 3D and a small integrated
one to save power while on facebook. Setting it to use the correct 3D
card has helped some players. Use the internet to find out how to do
that. Screenhot of such controll panel, though it might look different
on different computers:

![File: Graphic_cards_selection.png](_Graphic_cards_selection.png
"File: Graphic_cards_selection.png")

### Nvidia

#### I am having really bad framerates (FPS)\!

Turn off 'threaded optimizations' for Spring in the nVidia control
panel, enable "Compress textures" in SpringSettings.

![MToptimizations.png](MToptimizations.png "MToptimizations.png")

#### After playing Spring, in background running firefox window is white or gray.

Disable Anti-Aliasing / decrease graphic-quality (\<=high) in
SpringSettings.

#### Shadows on Units doesn't work

![Shadows_fail.jpg](Shadows_fail.jpg "Shadows_fail.jpg")

Check if Shadows and AdvUnitShading is enabled, update your graphics
driver.

#### It crashes/hangs

  - try disabling shadows (SpringSettings)
  - try disabling advanced map shading (AdvMapShading=0)

### Intel

#### Why does spring hang for a few seconds?

This bug occurs on maps like FolsomDamDeluxeV2, Tangerline. FPS suddenly
drops to 1 and game runs very slowly. This seems to be an Intel driver
bug. For Windows Vista/7 try updating driver up to 8.15.10.2246 or
newer. For Windows XP there is no solution yet.

Related forum threads:

  - [Intel HD Graphics Driver
    issue?](http://springrts.com/phpbb/viewtopic.php?f=11&t=23541)
  - [Performance issues on Intel
    X4500](http://springrts.com/phpbb/viewtopic.php?f=11&t=23081)

#### Fonts are unreadable

![IntelBorkedFonts.png](IntelBorkedFonts.png "IntelBorkedFonts.png")

This is a driver bug, try to update/downgrade your driver.

#### It crashes, hangs etc...

Possible fixes are:

  - disabling texture-compression at SpringSettings
  - disabling reflective units at SpringSettings
  - disable ReflectiveWater
  - [updating your driver](http://downloadcenter.intel.com/)
  - use linux\! (yes, this hint sucks, but the open-source-drivers seems
    to work better...)

### ATI/AMD

First of all, if you encourage a graphics related problem on ATI/AMD
graphic device update your drivers to the latest version [ATI/AMD
dowload](http://support.amd.com/us/gpudownload/Pages/index.aspx).

#### I've got the most recent drivers and the game crashes in atioglxx.dll

As of Spring 0.80.5, use only basic or dynamic water. Bump water with
disabled shore waves should also work. Reflective or refractive water
will make the game crash after 15-20 minutes due to a memory leak.

Spring 0.81.2 and/or Catalyst 10.2 drivers or newer should fix this
problem.

if the game crashes immediatly after the loading screen is finished
("Finalizing") in the Zero-K or Gundam mods and the video card is based
on the RV670 GPU (some models of: 3690, 3850, 3870, 4570, 4730, 3730,
3610, 4580, 4750, 3750, 2600 XT/PRO, 3830) Catalyst 8.12 drivers may fix
it (windows xp 32-bit, possibly other NT5-based 32-bit platforms),
however even with that driver there may still be a crash (not immediatly
after the loading screen, as soon as the simulations starts) in
Annihilation-based mods that use RED UI, the same lua-based atioglxx.dll
crash also happens with the 1944 mod.

also note that later versions of Catalyst drivers for these cards reduce
performance in OpenGL applications (windows xp 32-bit, possibly other
NT5-based 32-bit platforms) (found at least in: spring, quake3 and
Nexuiz), for spring the most significant drop (by \~15%) appears in 9.10
and higher Catalyst versions (more than 15%), if you have one of the
lower-performing models of these and don't use shadows you may want to
try the Catalyst 8.3 and 8.4 drivers (they do not support shadows but
should work \~5% faster compared to 8.12) but those drivers may be less
stable

#### I've got a notebook and official ATI/AMD drivers refuse to install, what to do?

First of all, make sure you're installing the 'AMD Mobility Radeon'
driver pack branch. Use [ATI Mobility
Modder](http://www.driverheaven.net/modtool.php) or unofficial drivers -
DNA or Omega. Use [Google](http://google.com) or get them from
[guru3d](http://downloads.guru3d.com/Videocards----ATI-Catalyst-\(Modified\)_c24.html).

#### UI disapears after 5-10 mins of play on old ATI videocards

In cmdcolors.txt, simply comment out or remove the following lines:

`stipplePattern 0xffcc`
`stippleFactor 1`
`stippleSpeed 1.0`

The problem detected on:

  - ATI Radeon X3200 with latest drivers
    ([ref](http://springrts.com/phpbb/viewtopic.php?f=11&t=20817))
  - ATI Radeon 9500 with Omega drivers 3.8.442
    ([ref](http://springrts.com/phpbb/viewtopic.php?f=11&t=23526))

#### I see the complete screen full of red/green/yellow or giant dots on minimap

![Redui-minimap-bug.pngâ€Ž](Redui-minimap-bug.pngâ€Ž
"Redui-minimap-bug.pngâ€Ž")

This is a bug somewhere in LUA drawing with ATI/AMD. Disable widgets
that draw via F11 menu to find the one. There is no real fix. A Widget
causing this is "Red UI Minimap", "Highlight Units" or "Chili Minimap".
Setting "Max nano simultaneous particles" (SpringSettings) seems to
help, too.

#### I see big green rectagle on minimap

![AMD-Minimap-green_rectangle-bug.png](AMD-Minimap-green_rectangle-bug.png
"AMD-Minimap-green_rectangle-bug.png")

Try to set
[MiniMapDrawProjectiles](Springsettings.cfg#MiniMapDrawProjectiles "wikilink")
in Spring settings to 0.

#### The textures looks scary

![Ati-drawing-issues.jpg](Ati-drawing-issues.jpg
"Ati-drawing-issues.jpg")

This is a known ATI/AMD-bug. Try using different driver, preferably
other than 10.5, 10.6, 10.7 -\> newer driver pack with fixed OpenGL
driver should be fine.

#### Units are almost invisible, except for same black pieces

For example on Radeon X1300/X1550 Series.

![<File:InvisibleUnitBug_Radeon_X1300X1550AdvUnitShading.jpg>](InvisibleUnitBug_Radeon_X1300X1550AdvUnitShading.jpg
"File:InvisibleUnitBug_Radeon_X1300X1550AdvUnitShading.jpg")

Set
[Springsettings.cfg\#AdvUnitShading](Springsettings.cfg#AdvUnitShading "wikilink")
= 0

#### It crashes always at start, hangs etc...

Check [infolog.txt](infolog.txt "wikilink"), as it mostly contains hints
whats the cause for the crash. Possible fixes are:

  - try the [safemode](springsettings.cfg#Safemode "wikilink") / set
    [springsettings.cfg](springsettings.cfg "wikilink") safemode values.
  - updating or even downgrading [ATI driver](http://support.amd.com/)

## Sound

### The Sound is crackling/pausing in Windows, what can i do?

Try:

  - Update the sounds driver
  - Enable SystemSoundsService in Vista/Seven

### I am having sound problems under Linux\! What can i do?

In more then 90% of the cases, this is caused by PulseAudio. If this is
the problem, there are three known solutions to solve it. Use one of
them.

#### disable sound effects

Make sure you have the OpenAL-Soft configuration utility. You might want
to run:

<code>

    # install
    sudo apt-get install alsoft-conf
    # run
    alsoft-conf

</code>

If you're not on a debian-based distribution, you can download the
source from the project's homepage:
<http://www.anduin.net/~angasule/?x=entry:entry091211-133213>. You can
also check if there's a newer version. <code>

    #download
    wget http://www.anduin.net/~angasule/fp-content/attachs/alsoft-conf_1.4.3.tar.gz
    #extract
    tar xvf alsoft-conf_1.4.3.tar.gz
    cd alsoft-conf-1.4.3
    #compile
    cmake .
    make
    #run
    ./alsoft-conf

</code>

In the "Effects" tab remove everything from "Allowed effects".

#### disable non-ALSA (preferred)

run alsoft-conf (for installation see above)

In the "backend" tab, keep only "ALSA" on the left column, then save.
Done\!

*Side Note:* ALSA is redirected to the PulseAudio layer when installed.

## Misc

### Middle mouse button does not work ingame

If you use Logitech Setpoint be aware that it sets your middle mouse
button by default to 'Autoscroll'. It should be set to 'Middle button'
instead. Change the setting in Setpoint.

### Spring crashes after Error opening cache\\ ... in infolog.txt

`  [f=0000000] Reading Estimate PathCosts [8]`
`  [f=0000000] Error opening cache\paths\...`

this is a known bug in 0.82.7.1. Your cpu also has many cores? Then try
to set HardwareThreadCount=2" in [springrc](springrc "wikilink"). Spring
tries to create the PathCache with to many threads in parallel and
crashes because out of memory.

### I have a problem that is not described here\! What can i do?

There is a number of things you can do, among these are:

  - Search in the [Help & Bugs
    Forum](http://springrts.com/phpbb/viewforum.php?f=11), and ask if
    you can not find a suiting topic.
  - Check the games forum or homepage.
  - Look at the [Linux only
    FAQ](Gentoo_install#Linux_specific_Troubleshooting "wikilink").
  - Ask for help in the lobby in a suiting channel, eg: \#springlobby,
    \#de, \#fr, \#ai, \#main
  - Ask the FAQ-Bot in the lobby in channel \#springlobby. To get a list
    of topics, write *\!faqlist* and then use *\!faq <topic-name>* to
    get the help text. For example, try *\!faq rename*.

### The ingame chat spams a lot of cryptic error messages

This is most likely a problem with the game's Lua scripting. Report it
in the games forum or its bug tracker. [Here](Bugs "wikilink") are some
hints how to so.

[Category:FAQ](Category:FAQ "wikilink")