[Development](Engine_Development "wikilink") \< [Lua
Scripting](Lua_Scripting "wikilink") \<

## FBO

**gl.CreateFBO**

` ( [ table initialization ] ) -> userdata `[`fbo`](Lua_FBO#Userdata_FBO "wikilink")

<font color=darkgreen>

` initialization table can contain:`

`   attachment ::= luaTex or RBO or nil or { luaTex [, num `[`target`](Lua_ConstGL#FBO_Targets "wikilink")` [, num level ] ] }`

`   {`
`     depth   = attachment,`
`     stencil = attachment,`
`     color0  = attachment,`
`     color1  = attachment,`
`     color2  = attachment,`
`     ..`
`     color15 = attachment,`
`     drawbuffers = { GL_COLOR_ATTACHMENT0_EXT, GL_COLOR_ATTACHMENT3_EXT, ..}`
`   }`

</font>

**gl.DeleteFBO** <font color=darkgreen>(This doesn't delete the attached
objects\!)</font>

` ( fbo ) -> nil`

**gl.IsValidFBO**

` ( fbo [, number `[`target`](Lua_ConstGL#FBO_Targets "wikilink")` ] ) -> boolean valid [, number `[`status`](Lua_ConstGL#FBO_Status "wikilink")` ]`

**gl.ActiveFBO**

` ( fbo [, number `[`target`](Lua_ConstGL#FBO_Targets "wikilink")` ] [, boolean identities ] , lua_function, arg1, arg2, ... ) -> nil`

**gl.UnsafeSetFBO** <font color=darkgreen>(Binds a FBO like
gl.ActiveFBO() does, but you have to unbind it yourself\!)</font>

` ( nil [, number `[`target`](Lua_ConstGL#FBO_Targets "wikilink")` = GL_FRAMEBUFFER_EXT ] ) -> nil `<font color=darkgreen>`(Bind default screenbuffer)`</font>
` ( fbo [, number `[`target`](Lua_ConstGL#FBO_Targets "wikilink")` = fbo.target ] ) -> nil`

**gl.RawBindFBO** <font color=darkblue> (Replaces UnsafeSetFBO starting
from 104.0.1-1003-gb3e02a6 maintenance)</font>

` ( nil [, number `[`target`](Lua_ConstGL#FBO_Targets "wikilink")` = GL_FRAMEBUFFER_EXT ] [, number rawFboId = 0] ) -> nil `<font color=darkgreen>`(Bind default or specified via rawFboId numeric id of FBO)`</font>
` ( fbo [, number `[`target`](Lua_ConstGL#FBO_Targets "wikilink")` = fbo.target ] ) -> number previouslyBoundRawFboId`

**gl.BlitFBO** <font color=red>needs GLEW_EXT_framebuffer_blit</font>

` ( int x0Src,y0Src,x1Src,y1Src,`
`   int x0Dst,y0Dst,x1Dst,y1Dst`
`   [, number mask = `[`GL_COLOR_BUFFER_BIT`](Lua_ConstGL#Clear_Bits "wikilink")` [, number filter = GL_NEAREST ] ] ) -> nil`

` ( fboSrc , int x0Src,y0Src,x1Src,y1Src,`
`   fboDst , int x0Dst,y0Dst,x1Dst,y1Dst`
`   [, number mask = `[`GL_COLOR_BUFFER_BIT`](Lua_ConstGL#Clear_Bits "wikilink")` [, number filter = GL_NEAREST ] ] ) -> nil`

### Userdata FBO

`  `<font color=darkgreen>`attachment ::= luaTex or RBO or nil or { luaTex or RBO [, num `[`target`](Lua_ConstGL#FBO_Targets "wikilink")` [, num level ]] }`</font>

` write-only methods are:`
`   `**`fbo.depth`**`   = attachment`
`   `**`fbo.stencil`**` = attachment`
`   `**`fbo.color0`**`  = attachment`
`    ..`
`   `**`fbo.color15`**` = attachment`
`   `**`fbo.drawbuffers`**` = { GL_COLOR_ATTACHMENT0_EXT, GL_COLOR_ATTACHMENT3_EXT, ..}`
`   `**`fbo.readbuffer`**`  = GL_COLOR_ATTACHMENT0_EXT`

## RBO

**gl.CreateRBO**

` ( int xsize, int ysize,`
`   [ {`
`     target = GL_RENDERBUFFER_EXT,`
`     format = `[`GL_RGBA`](Lua_ConstGL#RBO_Formats "wikilink")`,`
`     [samples = number], `<font color=darkblue>` any number here will result in creation of multisampled RBO (Added in 104.0.1-1015-g8e36ef2 maintenance)`</font>
`   } ]) -> userdata `[`rbo`](Lua_FBO#Userdata_RBO "wikilink")

**gl.DeleteRBO**

` ( rbo ) -> nil`

### Userdata RBO

` read-only methods are:`
`   `**`rbo.target`**`  = number`
`   `**`rbo.format`**`  = `[`number`](Lua_ConstGL#RBO_Formats "wikilink")
`   `**`rbo.xsize`**`   = number`
`   `**`rbo.ysize`**`   = number`
`   `**`rbo.valid`**`   = boolean`
`   `**`rbo.samples`**` = number `<font color=darkblue>` will return globalRendering->msaaLevel for multisampled RBO or 0 otherwise (Added in 104.0.1-1015-g8e36ef2 maintenance)`</font>

[Category: Lua](Category:_Lua "wikilink")