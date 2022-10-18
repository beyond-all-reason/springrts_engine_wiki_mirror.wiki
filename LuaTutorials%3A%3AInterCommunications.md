[Development](Engine_Development "wikilink") \< [Lua
Scripting](Lua_Scripting "wikilink") \<

<span class=note> Note
[LuaUnitScripts](Animation-LuaScripting "wikilink") are \`gadgets
synced\`.</span>

# Inter Lua Communications

## gadgets synced -\> gadgets unsynced

  - [RulesParams](Lua_SyncedCtrl#RulesParams "wikilink") [(read
    funcs)](Lua_SyncedRead#RulesParams "wikilink")
  - [SendToUnsynced](Lua_System#Synced "wikilink")
  - [SYNCED](Lua_sync_to_unsync "wikilink")

## gadgets synced -\> widgets

  - [RulesParams](Lua_SyncedCtrl#RulesParams "wikilink") [(read
    funcs)](Lua_SyncedRead#RulesParams "wikilink")

## gadgets unsynced -\> widgets

  - Script.LuaUI

## widgets, gadgets unsynced -\> gadgets synced

  - [LuaMessages](Lua_UnsyncedCtrl#SendLuaMessage "wikilink")

# Intra Lua Communications

## gadgets synced -\> gadgets synced

  - [RulesParams](Lua_SyncedCtrl#RulesParams "wikilink") [(read
    funcs)](Lua_SyncedRead#RulesParams "wikilink")
  - GG
  - Script.LuaRules / Script.LuaGaia

## gadgets unsynced -\> gadgets unsynced

  - GG
  - Script.LuaRules / Script.LuaGaia

## widgets -\> widgets

  - WG

## widgets -\> widgets (other players)

  - [LuaMessages](Lua_UnsyncedCtrl#SendLuaMessage "wikilink")

## Further Reading

[category: Lua](category:_Lua "wikilink")