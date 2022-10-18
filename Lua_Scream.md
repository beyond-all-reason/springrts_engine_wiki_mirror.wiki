[Development](Engine_Development "wikilink") \< [Lua
Scripting](Lua_Scripting "wikilink") \<

## Scream UserData Object

**Script.CreateScream**

` ( ) -> userdata scream`

` `<font color="#55ee99">`This creates an userdata object, which calls a special`
` user-defined function, when the object gets destroyed`
` (->garbage collector).`
` You use it like the follow:`</font>

` `**`local``   ``myScream``   ``=``   ``Script.CreateScream()`**
` `**`myScream.func``   ``=``   ``function()``
 ``Spring.Echo("AHHHHHH")``   ``end`**

[category: Lua](category:_Lua "wikilink")