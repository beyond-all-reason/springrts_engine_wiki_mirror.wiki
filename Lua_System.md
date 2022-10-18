[Development](Engine_Development "wikilink") \< [Lua
Scripting](Lua_Scripting "wikilink") \<

# All Lua Contexts

` `<span class=note>`known_callins = {`
``   ["CallInName"] = { unsynced = boolean, controller = boolean }, (`controller` is true for``
`      all CallIns which's return values are used by the engine for synced code,`
`       e.g. "AllowUnitCreation" is a controller)`
`   ...`
` }`

## Special team constants

# LuaUI only

# LuaGadgets only

## Synced

or

` `<span class=note>`access = {`
`   [ctrl = number teamID,]`
`   [read = number teamID,]`
`   [select = number teamID,]`
` }`</span>

## Unsynced

or

` `<span class=note>`access = {`
`   [ctrl = number teamID,]    (limits Spring.GiveOrderXYZ)`
`   [read = number teamID,]    (limits reading of unit params, e.g. Spring.GetUnitLosState)`
`   [select = number teamID,]    (limits Spring.SelectUnitXYZ)`
` }`</span>

# LuaRules only

## Synced

[category: Lua](category:_Lua "wikilink")

[category: Lua](category:_Lua "wikilink")