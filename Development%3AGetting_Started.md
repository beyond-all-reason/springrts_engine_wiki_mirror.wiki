[Development](Engine_Development "wikilink") \< Getting Started

# Starting Spring Development

**NOTE: Outlined below is information on assisting with the development
of the Spring source itself. For information about developing a game
(units, widgets, maps, etc.) see the
[Gamedev:Main](Gamedev:Main "wikilink") page.**

**[Even if you are developing a game, it is highly recommended that you
get the engine source. Engine source + full text search: DO
IT.](EngineSource_for_GameDevs "wikilink")**

## Overview

To start development, you will need:

1.  To read the [Coding_Standards](Coding_Standards "wikilink")
2.  A good code manipulation program:
    [Development_IDEs](Development_IDEs "wikilink")
3.  [Compiling](Building_spring "wikilink") the source code

## Learning C++

You will need to know C++ to modify or understand Spring's source code.
If you are interested in learning C++, see
[Learning_CPP](Learning_CPP "wikilink")

However please note that badly designed code (code created by a C++
novice for example), even if working will likely not be included in the
spring code. Spring is a large project, and therefore it is necessary to
stay away from hack jobs and create general solutions to problems.

# Source Code Documentation

The [doxygen documentation](https://springrts.com/dl/buildbot/doc/) can
provide an overview about the source, directory structure and its
dependencies. Unfortunately, there is no server running it, so you need
to make them on your own, to do this, install doxygen and run "doxygen"
in spring source directory (will take some time).

An explanation on how the code is executed in game can be found in the
[Spring Engine Code](Spring_Engine_Code "wikilink") page.

## Development Guidelines

Before starting to make modifications to the source, take a look at the
[development guidelines](development_guidelines "wikilink") which
outlines some important things to think about. To find something
interesting to work on, look for todos in the
[forum](http://springrts.com/phpbb/viewforum.php?f=60). You can also
check in the forums to see what others are doing. If you do edit the
code, please add [Doxygen style
comments](Doxygen_style_comments "wikilink") to the code, which will
then enhance the source code documentation.

## Keep track what others do

If you develop with others, you need to know what they do. You can
browse the source [at our
github-page](http://github.com/spring/spring/tree/develop), and there is
a [commit
newsfeed](http://github.com/feeds/spring/commits/spring/develop).

## Buildbot and Stacktrace translator

A buildbot server is
[here](http://buildbot.springrts.com/waterfall?reload=60) available to
automatically compile Spring, the default AIs and make the installer. It
can also [translate stacktraces](http://stacktranslate.springrts.com/)
directly from uploaded [infolog.txt](infolog.txt "wikilink") files.

# Important Developer Tasks

## [Profiling](Engine_Profiling "wikilink")

## [How to debug SyncErrors](Debugging_sync_errors "wikilink")

## [Debug GFX problems](Debug_GFX_problems "wikilink")

# How to get your code included

If you create something that you think should be included in the
official source tree please create a pull request to the develop branch
of the spring repository on github.com.

Make sure that your changes:

1.  Were successfully tested locally.
2.  Conform with the [Coding Standards](Coding_Standards "wikilink").
3.  Are spread over an appropriate amount of commits - Please refrain
    from combining many individual changes into a single commit and from
    including merge commits.
4.  Include an update to the changelog if it's a major change - this is
    not to save work for the devs, but mostly to provide a concise
    explanation of what the pull request changes.

Post in the [development
forum](http://springrts.com/phpbb/viewforum.php?f=12) or drop in
[\#sy](IRC "wikilink") after creating the pull request (or while coding
it) to get feedback and eventually to have it included.

# Spring Engine TODO list

If you want to code something, look into the [New Developers
Forum](http://springrts.com/phpbb/viewforum.php?f=60) for TODOs. There
is also a [feature request
forum](http://springrts.com/phpbb/viewforum.php?f=21), which may give
you some ideas. Don't be overwhelmed by the sheer number of (silly)
requests though\!

Alternatively, you may just search the code for the [famous comment
tags](http://en.wikipedia.org/wiki/Comment_%28computer_programming%29#Tags),
for example on linux:

The Bugtracker contains a [long
todo-list](http://springrts.com/mantis/view_all_bug_page.php) as well.

There are also some [project proposals](Project_proposals "wikilink").

# Development links

  - [View the latest source in a web
    browser](http://github.com/spring/spring/)
  - \[<https://springrts.com/dl/buildbot/doc/>/engine/ Doxygen
    documentation\]
  - [Bug Tracking System](http://springrts.com/mantis/)
  - [buildbot](http://buildbot.springrts.com/waterfall?reload=60)
  - [buildbot builds](http://springrts.com/dl/buildbot/)
  - \[<https://springrts.com/dl/buildbot/doc/>/engine/d9/d28/group__unitsync__api.html
    Unitsync API docs\]
  - [Developer Meetings](Development:Minutes "wikilink")
  - [Stacktrace Translator](http://stacktranslate.springrts.com)
    (translates stacktraces from official win32 builds)
  - [SourceForge project
    page](http://sourceforge.net/projects/springrts)
  - [Web site repository](http://github.com/spring/spring-website/)

# Legal

The Spring engine and content in the main installer is Free Software,
distributed under the GPL license. You may distribute the Spring Engine
freely, modify its contents, or redistribute the source. For details,
please read the license, which is included in the installer and source
code.

If you wish to use a game or mod in a game CD, promote it in a magazine,
or promote it on another website, please contact the game's maintainers.
The Spring Project is not responsible for the legal status of any games
built with or using this engine, and does not support redistribution of
illegal content.

[Category:Engine Dev](Category:Engine_Dev "wikilink")