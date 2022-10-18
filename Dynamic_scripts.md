<big>changing unitdef ingame by animdef </big>

exemple: <code>

local=word --define a variable storage

word=UnitDefs\[unitDefID\].turnRate --store the turnrate in word
variable

Spring.MoveCtrl.SetGroundMoveTypeData((unitID),"turnRate",6280) --set a
new turnrate at the 6280 value</code>

\==there is diferent instruction for change diferent cathegory of data
in UnitDef <file:==>

  -
<!-- end list -->

  -
    Spring.SetUnitSensorRadius ( number unitID, string type, number
    radius ) -\> nil | number newRadius

`type can be:`
`"los","airLos","radar","sonar","seismic","radarJammer","sonarJammer"`

  -
<!-- end list -->

  -
    Spring.MoveCtrl.SetAirMoveTypeData

`( number unitID, string key, value  ) -> nil`
`( number unitID, table values ) -> nil`
`supported keys:`
`numbers:`
`  wantedHeight`
`  myGravity`
`  maxBank`
`  maxPitch`
`  turnRadius`
`  maxAcc`
`  maxAileron`
`  maxElevator`
`  maxRudder`
`booleans:`
`  collide`
`  useSmoothMesh`

  -
<!-- end list -->

  -
    Spring.MoveCtrl.SetGroundMoveTypeData

`( number unitID, string key, value  ) -> nil`
`( number unitID, table values ) -> nil`
`supported keys:`
`numbers:`
`  baseTurnRate`
`  turnRate`
`  accRate`
`  decRate`
`  maxSpeed`
`  maxReverseSpeed`
`  requestedSpeed`
`  requestedTurnRate`
`booleans:`
`  floatOnWater`

  -
<!-- end list -->

  -
    Spring.MoveCtrl.SetGunshipMoveTypeData

`( number unitID, string key, value  ) -> nil`
`( number unitID, table values ) -> nil`
`supported keys:`
`numbers:`
`  wantedHeight`
`  turnRate`
`  accRate`
`  decRate`
`  altitudeRate`
`  currentBank`
`  currentPitch`
`  breakDistance`
`booleans:`
`  collide`
`  useSmoothMesh`
`  bankingAllowed`
`  dontLand`
`  airStrafe`

  -   - NOTE: not all keys and not all values may work correctly.

[Category:Emmanuel](Category:Emmanuel "wikilink")