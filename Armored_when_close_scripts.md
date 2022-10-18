\--activation of the UnitDef modifier--

in UnitDef the tag `damagemodifier=0.1,` mean 1/10 of damage will be
deduced of health when activated by the AnimDef switch

  - know the state of armored and the armormodifier

<code> local armored,numberarmorMultiple

armored,numberarmorMultiple=Spring.GetUnitArmored(unitID) </code>

  - armor of UnitDef activated when variable set to 1

<code> local doorclosed

if doorcloosed=1

then

Spring.SetUnitArmored(unitID,true)

else

Spring.SetUnitArmored(unitID,false)

end </code>

  - [SpringRtsTutorialAnimDef](SpringRtsTutorialAnimDef "wikilink")
    return to the list of animDef exemples

[Category:Emmanuel](Category:Emmanuel "wikilink")