[Linux Setup Guide](Linux "wikilink") \<

# Linux Packaging

## Notification

[RSS feed for upcoming
releases](http://springrts.com/phpbb/feed.php?mode=news) (*News* forum
feed)

Usually, releases get promoted one day before being set live on the
server.

## Packagers

Nicknames and how to best contact them.

### [Ubuntu](Ubuntu_install "wikilink")

**koshi** - [Forum:
*koshi*](http://springrts.com/phpbb/memberlist.php?mode=viewprofile&u=5787),
Lobby: *_koshi_*

**det** - [Forum:
*det*](http://springrts.com/phpbb/memberlist.php?mode=viewprofile&u=1213),
Lobby: *det\[THE\]dave*

**Tobi** - [Forum:
*Tobi*](http://springrts.com/phpbb/memberlist.php?mode=viewprofile&u=596),
Lobby: *\[RoX\]Tobi*

**YokoZar** - [Forum:
*YokoZar*](http://springrts.com/phpbb/memberlist.php?mode=viewprofile&u=5670),
Lobby: *???*

### [Debian](Debian_install "wikilink")

**mammadori** -
[Forum:*mammadori*](http://springrts.com/phpbb/memberlist.php?mode=viewprofile&u=9045),
Lobby:*\*mammadori\*??*

**jandd** -
[Forum:*jandd*](http://springrts.com/phpbb/memberlist.php?mode=viewprofile&u=9301)
&
[*gilboa*](http://springrts.com/phpbb/memberlist.php?mode=viewprofile&u=9727),
Lobby:*\*jandd\*??*

### [Slackware](Slackware_install "wikilink")

**MelKor** -
[Forum:*MelKor*](http://springrts.com/phpbb/memberlist.php?mode=viewprofile&u=10340),
Lobby:*\*MelKor\*??*

**1467** -
[Forum:*1467*](http://springrts.com/phpbb/memberlist.php?mode=viewprofile&u=10639),
Lobby:*\*1467\*??*

### [Mandriva](Mandriva_install "wikilink")

<font color="red">(no one?)</font>

### [OpenSUSE](OpenSUSE_install "wikilink")

### [Fedora](http://projects.springlobby.info/projects/springlobby/wiki/Install#Fedora-10)

**gilboa** -
[Forum:*gilboa*](http://springrts.com/phpbb/memberlist.php?mode=viewprofile&u=9727)

### [Gentoo](Gentoo_install "wikilink")

## Guidelines

*Note:* This section is only of interest for Linux package maintainers.

Here we outline the packaging scheme currently recommended by the engine
development team.

### Binary Distros

We recommend using `CMAKE_BUILD_TYPE=RELWITHDEBINFO`, and later
splitting the debug symbols off into separate files with a command like
this:

<font color="#77DD00"><code>

    #!/bin/sh

    MINGW_HOST="i586-mingw32msvc-" # depends on your version of MinGW
    if [ $(expr match "${TARGET_OS}" 'win') -gt 0 ]; then
        # when compiling for windows
        HOST_PREFIX="${MINGW_HOST}"
        FILE_LIST="spring.exe spring-dedicated.exe spring-headless.exe unitsync.dll $(find AI/Skirmish -name SkirmishAI.dll | xargs echo)"
    else
        # when compiling for linux
        HOST_PREFIX=""
        FILE_LIST="spring spring-dedicated spring-headless libunitsync.so $(find AI/Skirmish -name libSkirmishAI.so | xargs echo)"
    fi

    for toStripFile in ${FILE_LIST}; do
        if [ -f "${toStripFile}" ]; then
            debugFile=${toStripFile}.dbg
            echo "stripping debug-symbols from ${toStripFile} to ${debugFile} ..."
            # create debugFile
            ${HOST_PREFIX}objcopy --only-keep-debug ${toStripFile} ${debugFile}
            # strip toStripFile
            ${HOST_PREFIX}strip --strip-debug --strip-unneeded ${toStripFile}
            # connect debugFile to toStripFile
            # This should only be done if you want to painlessly use GDB.
            # For getting a translated stack-trace in infolog.txt, this is not required.
            # It will slow down spring a lot at runtime, if you do this,
            # and keep the debug symbols around.
            #${HOST_PREFIX}objcopy --add-gnu-debuglink=${debugFile} ${toStripFile}
        fi
    done

</code></font>

**main packages (*package* \~ *deps*):**

    springrts-gamedata
    springrts-engine-default ~ springrts-gamedata
    springrts-engine-default-dbg ~ springrts-engine
    springrts-engine-dedicated
    springrts-engine-dedicated-dbg ~ springrts-engine-dedicated
    springrts-engine-headless ~ springrts-gamedata
    springrts-engine-headless-dbg ~ springrts-engine-headless
    springrts-unitsync ~ springrts-gamedata
    springrts-unitsync-dbg ~ springrts-unitsync

**meta packages:**

    springrts-engine ~ springrts-engine-default
    springrts-engine-dbg ~ springrts-engine springrts-engine-default-dbg
    springrts ~ springrts-engine unitsync
    springrts-dbg ~ springrts springrts-engine-dbg unitsync-dbg

### Source Distros

    springrts [default -dedicated -headless unitsync]

[Category:Linux](Category:Linux "wikilink")