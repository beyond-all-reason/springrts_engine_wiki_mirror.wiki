## (New) C++ AI Interface Wrapper

#### Forum threads

  - [AI Interface redesign (in
    C)](http://springrts.com/phpbb/viewtopic.php?f=15&t=15019)

#### Description

This AI interface wrapper is written in C++. It allows C++ Skimrish AI
devs to write AIs in a more future proof way than the [legacy
wrapper](AIWrapper:LegacyCpp "wikilink"), which is meant to be replaced
by this wrapper over time. Use this, and not the legacy wrapper for new
C++ AIs.

The source is not yet in springs *master* branch, but in the *cppintnew*
one under: *{spring_source}/AI/Wrappers/Cpp/*

### Used By

#### Skirmish AIs

  - **[CppTestAI](AI:CppTestAI "wikilink")**
  - **[Shard](http://springrts.com/phpbb/viewtopic.php?f=15&t=22582)**

#### Download

Included in the spring engine source code.

#### Source

The source can be found in the *cppintnew* branch under:
*{spring_source}/AI/Wrappers/Cpp/*

#### Bugs

**Known Crashes:**

  - None

**Missing Features:**

  - compleet ID -\> OO object wrapping (eg no more unitIDs, but only
    Unit OO objects)

Please report bugs under [Mantis](http://springrts.com/mantis/) to the
AI subproject.

#### How to compile

It is compiled directly into AIs using it. Refer to springs Scons or
CMake build files.

*' [\<- Back to AI page](AIs "wikilink")*'

[Category: AIWrapper](Category:_AIWrapper "wikilink")