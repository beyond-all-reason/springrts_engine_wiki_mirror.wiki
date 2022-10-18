## Legacy/Old C++ AI Interface Wrapper

#### Forum threads

  - [AI Interface redesign (in
    C)](http://spring.clan-sy.com/phpbb/viewtopic.php?f=15&t=15019)

#### Description

This AI interface wrapper is written in C++. It allows spring to load
AIs written for the old C++ AI interface of spring, and should not be
used for new projects.

### Used By

#### Skirmish AIs

  - **[AAI](AI:AAI "wikilink")**
  - **[E323AI](http://springrts.com/phpbb/viewtopic.php?f=15&t=19450)**
  - **[KAIK](AI:KAIK "wikilink")**
  - **[NTai](AI:NTAI "wikilink")**
  - **[NullLegacyCppAI](AI:NullLegacyCppAI "wikilink")**
  - **[RAI](AI:RAI "wikilink")**

### Download

#### Binary

It comes with a spring default install.

#### Source

The source can be found under: *{spring_source}/AI/Wrappers/LegacyCpp/*

### Bugs

Known crashes:

  - None

Please report bugs under [Mantis](http://springrts.com/mantis/) to the
AI subproject.

### How to compile

It is compiled directly into AIs using it. Refer to springs Scons or
CMake build files.

### How to study body of API function

Open *AI\\Wrappers\\LegacyCpp\\AIAICallback.cpp*, search for desired
function, detect appropriate Clb_\* function. Then open
*rts\\ExternalAI\\SSkirmishAICallbackImpl.cpp* and find goal function
body. Also you may try to read additional info in
*rts\\ExternalAI\\Interface\\SSkirmishAICallback.h* file for Clb_\*
function.

*' [\<- Back to AI page](AIs "wikilink")*'

[Category: AIWrapper](Category:_AIWrapper "wikilink")