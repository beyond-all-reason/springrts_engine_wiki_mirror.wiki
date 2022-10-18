\---**know and change the on off button state**---

defined in UnitDef by the tags: `ActivateWhenBuilt=false,`
`OnOffable=true,`

switched by player or by script action

  - detect the switching of on/off button

<code> local starton startoff

function script.Activate ( )

starton=1

end

function script.Deactivate ( )

startoff=1

end

</code>

  - know the state of on/off

<code> local isactive

isactive==Spring.GetUnitIsActive(unitID)

</code>

  - change the on/off state(1=on,0=off)

<code> local something

if something==true

then SetUnitValue (20,1)

else SetUnitValue (20,0)

end </code>

  -   - note : the lua equivalent is maybe not possible

<!-- end list -->

  - [SpringRtsTutorialAnimDef](SpringRtsTutorialAnimDef "wikilink")
    return to the list of animDef exemples

[Category:Emmanuel](Category:Emmanuel "wikilink")