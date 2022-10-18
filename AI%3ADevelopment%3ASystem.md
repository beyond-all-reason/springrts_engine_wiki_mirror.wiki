[Development](Engine_Development "wikilink") \< [AI
Development](AI:Development "wikilink") \< AI API __NOTOC__

# Spring's AI API

## Design

Skirmish AIs are not loaded by the engine directly, but through an
interface library. This allows integration of AIs written in other
languages. An other idea made possible through this, is a library that
can load AIs over the network, and let them run on an AI server (NOTE:
this is not planned, just a possibility).

To get an idea of the overall code and runtime structure of Springs AI
Interface system, have a look at the following diagram.

![CAIInterfaceCodeStructure.png](CAIInterfaceCodeStructure.png
"CAIInterfaceCodeStructure.png")

*briefly:* AI Interfaces are plugins for the spring engine, while
Skirmish AIs are plugins for AI Interfaces.

Wrappers are comparable to AI Interfaces, but they rather lay between an
AI Interface and an AI. They consist of code that enhances an interface
or AI in some way, and they are compiled directly into the respective
library. An example of one is the Legacy C++ Wrapper. It makes the C/C++
AI Interface look like the old C++ AI interface of spring, is used by
KAIK and AAI for example, and its code is compiled directly into these
AI libraries.

For further info, see [AI Interface
Development](AI:Development:Interface "wikilink").

## History

Global AIs used by spring versions prior to 0.79 have used an AI
Interface with the following structure:

![CAIInterfaceCodeStructureOld.png](CAIInterfaceCodeStructureOld.png
"CAIInterfaceCodeStructureOld.png")

Therefore, AIs had to be written in C++, and be compiled with the same
compiler as the engine.

### Links (not relevant for Spring versions newer then 0.78)

  - **Metal Handler Class**: Cain has developed and released a Metal
    Handler Class that succesfully finds metal spots on maps, which can
    be a major stumbling block for many AI developers. Information about
    it can be found in [this
    thread](http://taspring.clan-sy.com/phpbb/viewtopic.php?t=2408).

<!-- end list -->

  - **[Krogothes Metal Class V3](Krogothes_Metal_class "wikilink")**: A
    useful mex spot finding algorithm, essential for any AI that uses
    metal extractors

<!-- end list -->

  - **Global AI Interface**: Jouninkomiko has a topic on the [Global AI
    Interface](http://taspring.clan-sy.com/phpbb/viewtopic.php?t=923)
    running here.

<!-- end list -->

  - **[Hugh's global AI
    tutorial](AI:Hughs_global_AI_tutorial "wikilink")**: Hugh's tutorial
    on writing an AI in C\#.

<!-- end list -->

  - **[Global AI .Net Interface](AI:CSAIInterface "wikilink")**: Write
    Global AIs in .Net, using Hugh Perkins's interface

<!-- end list -->

  - **[Global AI Java Interface](AI:JAI "wikilink")**: Write Global AIs
    in Java, using JAI

[Category: AI Dev](Category:_AI_Dev "wikilink")