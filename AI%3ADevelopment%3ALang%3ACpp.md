[Development](Engine_Development "wikilink") \< [AI
Development](AI:Development "wikilink") \< C++ AI Development

# Writing a Skirmish AI in C++

There are two ways of writing a C++ AI, using the [deprecated legacy
API](AIWrapper:LegacyCpp "wikilink") or the [C++ Wrapper
API](AIWrapper:Cpp "wikilink"). The legacy API is used for AIs using the
old interface ( e.g. KAI, RAI, AAI etc ).

For an example of an AI using the new OO C++ Wrapper interface, refer to
[Shard](AI:Shard "wikilink") by AF.

For further info, have a look at the forum:
<http://springrts.com/phpbb/viewtopic.php?p=552433#p552433>

## Start off

easiest is to copy the existing CpptestAI to a new folder:

<code>

    cp -rv AI/Skirmish/CppTestAI/* AI/Skirmish/myAI/

</code>

adjust AI/Skirmish/myAI/cont/data/AIInfo.lua, for example change "value
= 'CppTestAI'", "to 'myAI'".

## Compile

run cmake again in the root of the spring source to make the buildsystem
recoginize the newly created folder: <code>

    cmake .

</code>

To create the needed interface files run:

<code>

    make Cpp-AIWrapper

</code>

for each AI there exists such an target, for example:

<code>

    make myAI

</code>

to list all available targets run

<code>

    make help

</code>

[Category: AI Dev](Category:_AI_Dev "wikilink")