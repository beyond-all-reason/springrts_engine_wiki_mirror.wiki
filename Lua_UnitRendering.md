[Development](Engine_Development "wikilink") \< [Lua
Scripting](Lua_Scripting "wikilink") \<

## Unit & Feature Rendering

These functions are now also duplicated for features i.e.

**Spring.UnitRendering.SetLODCount**

` ( number unitID, int lodCount ) -> nil`

**Spring.UnitRendering.SetLODLength** <font color=#55ee99>(\`lod\` is
1-indexed)</font>

` ( number unitID, int lod, number lodLength ) -> nil`

**Spring.UnitRendering.SetLODDistance** <font color=#55ee99>(same as
SetLODLength(), but adjusted for 45deg FOV + 1024x768)</font>

` (number unitID,  int lod, number lodDistance ) -> nil`

**Spring.UnitRendering.SetPieceList**
<font color=#55ee99>(displayList=nil reset to default)</font>

` ( number unitID, int lod, int piece [, number displayList = nil ] ) -> nil`

**Spring.UnitRendering.GetMaterial** <font color=#55ee99>(creates a
material userdata)</font>

` ( `[`string``
 ``MaterialType`](Lua_UnitRendering#MaterialTypes "wikilink")`, `[`table``
 ``Material`](Lua_UnitRendering#Material_Table "wikilink")` ) -> `[`userdata``
 ``Material`](Lua_UnitRendering#Material_UserData "wikilink")

**Spring.UnitRendering.SetMaterial**

` ( number unitID, int lod, `[`string``
 ``MaterialType`](Lua_UnitRendering#MaterialTypes "wikilink")`, `[`userdata``
 ``Material`](Lua_UnitRendering#Material_UserData "wikilink")` | `[`table``
 ``Material`](Lua_UnitRendering#Material_Table "wikilink")` ) -> nil`

**Spring.UnitRendering.SetMaterialLastLOD**

` ( number unitID, `[`string``
 ``MaterialType`](Lua_UnitRendering#MaterialTypes "wikilink")`, int lastLOD ) -> nil`

**Spring.UnitRendering.SetMaterialDisplayLists**

` ( number unitID, int lod, `[`string``
 ``MaterialType`](Lua_UnitRendering#MaterialTypes "wikilink")`, `[`preDisplayList`](Lua_OpenGL_Api#Display_Lists "wikilink")`, `[`postDisplayList`](Lua_OpenGL_Api#Display_Lists "wikilink")` ) -> nil`

**Spring.UnitRendering.SetUnitUniform**
<font color=red>(unfinished)</font>

` ( number unitID, `[`string``
 ``MaterialType`](Lua_UnitRendering#MaterialTypes "wikilink")`, int lod, arg1, arg2, ... ) -> nil`

## Debug

**Spring.UnitRendering.Debug** <span class="note">(prints some usefull
debug informations)</span>

` ( [ number unitID ] ) -> nil`

## Lua's DrawXYZ-Callin

**Spring.UnitRendering.SetUnitLuaDraw** <span class="note">(enables the
LuaRules' DrawUnit callin)</span>

` ( number unitID, boolean enabled ) -> nil`

**Spring.FeatureRendering.SetFeatureLuaDraw**
<span class="note">(enables the LuaRules' DrawFeature callin)</span>

` ( number featureID, boolean enabled ) -> nil`

**Spring.UnitRendering.SetProjectileLuaDraw**
<span class="note">(enables the LuaRules' DrawProjectile callin)</span>

` ( number projectileID, boolean enabled ) -> nil`

## MaterialTypes

`"alpha"`
`"opaque"`
`"alpha_reflect"`
`"opaque_reflect"`
`"shadow"`

## Material UserData

<font color=red>none user accessible methods (yet)</font>

## Material Table

Prior to 102.0:

` material = {`
`   ["order"  = number ,]`
`   ["culling" = `[`number``
 ``face`](Lua_ConstGL#Culling "wikilink")` ,]`
`   ["shader" = `[`lua_shader`](Lua_GLSL_Api "wikilink")` | string "3do" | string "s3o" ,]`
`   `<span class=note>`(95.0: alias standard_shader)`</span>
`   ["deferred_shader" = { vertex = ..., ... } ,]`
`   `<span class=note>`(new in 95.0, alias deferred. Deferred fragment shaders must *ONLY* write to gl_FragData[i] where`
`     i = {0 = normals, 1 = diffuse, 2 = specular, 3 = emissive, 4 = misc})`</span>

`   ["texunits" = {`
`       [ [0] = { ["tex" = `<font color=#55ee99>[`see``
 ``gl.Texture`](Lua_OpenGL_Api#Textures "wikilink")</font>` ,]`
`                 ["enable" = boolean true ] }, ]`
`       [ [3] = `<font color=#55ee99>[`see``
 ``gl.Texture`](Lua_OpenGL_Api#Textures "wikilink")</font>`, ]`
`       `<span class=note>`(upto [15] and supports holes in it)`</span>
`     } ,]`

`   ["texunit0" = `<font color=#55ee99>[`see``
 ``gl.Texture`](Lua_OpenGL_Api#Textures "wikilink")</font>` ,]`
`    ...`
`   ["texunit7" = `<font color=#55ee99>[`see``
 ``gl.Texture`](Lua_OpenGL_Api#Textures "wikilink")</font>` ,]`

`   ["prelist"   = `[`lua_displaylist`](Lua_OpenGL_Api#Display_Lists "wikilink")` ,]`
`   ["postlist"  = `[`lua_displaylist`](Lua_OpenGL_Api#Display_Lists "wikilink")` ,]`
`   ["usecamera" = boolean ,]`
`   ["cameraloc" = number uniformLocation,]`
`   ["cameraposloc" = number uniformLocation,]`
`   ["camerainvloc"  = number uniformLocation,]`
`   ["sunposloc"     = number uniformLocation,] `<span class=note>`(new in 0.83)`</span>
`   ["shadowloc"       = number uniformLocation,]`
`   ["shadowparamsloc" = number uniformLocation,]`
` }`

Post 102.0:

Material tables are now expected to contain subtables defining the
uniforms; instead of

`  material = {shader = ..., cameraposloc = 123, texunits = ..., ...}`

say

`  material = {shader = ..., uniforms = {cameraposloc = 123, ...}, texunits = ..., ...}`

For a material that has both types of shader, supply "standardshader",
"deferredshader", "standarduniforms", and "deferreduniforms" as keys
i.e:

`  material = {standardshader = ..., standarduniforms = {...}, deferredshader = ..., deferredunifroms = { ... }, texunits = ..., ...}`

New keys for these uniform subtables can be

`    "viewmatrixloc"    // synonym for "cameraloc"`
`    "projmatrixloc"    // camera projection`
`    "viprmatrixloc"    // camera view-projection`
`    "viewmatrixinvloc" // synonym for "camerainvloc"`
`    "projmatrixinvloc" // camera inverse projection`
`    "viprmatrixinvloc" // camera inverse view-projection`
`    "shadowmatrixloc"  // synonym for "shadowloc"`
`    "cameradirloc"     // camera forward direction`
`    "sundirloc"        // synonym for "sunposloc"`
`    "rndvecloc"        // random 3-vector with length in [0, 1)`
`    "simframeloc"      // current simulation frame`
`    "visframeloc"      // current renderer frame`

[category: Lua](category:_Lua "wikilink")