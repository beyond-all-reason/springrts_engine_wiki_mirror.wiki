<span style="text-align:center">

# WeaponType

This is a weapon tag\! It allows you to bypass the
engine's auto detection and force the weapontype.
(example weaponType="StarburstLauncher")

<table width=730 border="2" cellpadding="4" cellspacing="0" style="margin: 1em 1em 1em 0; background: #41545c; border: 1px #aaa solid; border-collapse: collapse;">

<TR>

<th>

WeaponType

</th>

<th>

Description

</th>

</tr>

<TR>

<TD>

AircraftBomb (dropped=1)

</TD>

<TD>

Drops a ballistic projectile (aka Plasma) at the same movement vector as
the unit itself. It's only meant for planes. A plane that has a
CBombDropper as its weapon1 is a bomber. The CBombDropper automatically
calculates its burst and burstrate tags from its reload time and uses 5
as its reload time instead. It will fire if the first bomb would drop
within a circle roughly unitspeed\*burst\*burstrate so the longer the
burst and the faster the unit the larger the circle in which it will
drop instead of not firing and hoping the next attack run will pass that
circle.

</TD>

</TR>

<TR>

<TD>

BeamLaser (beamlaser=1)

</TD>

<TD>

Should be well known, this thing spawns a beam and does a portion of its
total damage each frame. It can't have a burst or burstrate, it can't
have collidefriendly=0, it can't be emit-sfxed if it has a beamtime
longer than one frame and its damage decreases over range if the
minIntensity=1 tag isn't used. The largebeamlaser tag allows changing
the visual effect of the laser, doesn't affect the behaviour of the
weapon itself in any way though. Beamlasers can be really annoying...
BTW, their beam doesn't collide with water so if they're set to
waterweapon=1 they can shoot normally even when underwater.

</TD>

</TR>

<TR>

<TD>

Cannon (anything that didn't trigger another weapon)

</TD>

<TD>

Aka plasma. Shoots a ballistic projectile. Unlike the DGun it aims
properly. Can't be emit-sfxed properly, maybe a ballistic DGun can fill
that role.

</TD>

</TR>

<TR>

<TD>

DGun (weaponname contains the word "disintegrator")

</TD>

<TD>

This shoots a fireball that travels in a straight line. The fireball has
no range limitation by itself so if it misses or is fired in FPS mode it
will travel across the whole map and further. DGuns don't properly check
their line of fire, if terrain is in the way they fire anyway. These
things are meant to be used with noexplode=1 but of course you CAN use
them without that, too. If ballistic=1 is set the fireball will be
affected by gravity, the weapon won't compensate for it though so it
will hit the ground before reaching the target. Might be useful for a
Scorched Earth mod or something since you'd have to aim it manually to
hit anything.

</TD>

</TR>

<TR>

<TD>

EmgCannon (lineofsight=1 and rendertype=4 and color=2)

</TD>

<TD>

Few know about this, it's a line of sight (i.e. not ballistic) weapon
that can use billboard rendering (looks like a sprite). No idea what
drawbacks this has, noone ever uses it.

</TD>

</TR>

<TR>

<TD>

Flame (lineofsight=1 and rendertype=5)

</TD>

<TD>

The flamethrower. A really annoying weapon. AFAIK it won't even aim
ahead of moving targets. Can't say much else about it since I haven't
tried using it much but overall I'd avoid the weapontype and fake the
effect somehow, it's not pretty when fast and won't hit jack when slow.

</TD>

</TR>

<TR>

<TD>

LaserCannon (lineofsight=1 and either beamweapon=1 or weaponname
contains "laser" (marked as "workaround for SWTA))

</TD>

<TD>

The OTA-style laser. Probably one of the least annoying weapons in the
engine. Its length is defined by the duration tag (together with the
speed), BTW.

</TD>

</TR>

<TR>

<TD>

LightningCannon (lineofsight=1 and rendertype=7)

</TD>

<TD>

An instant hit weapon like the Beamlaser except with a lightning graphic
and even more annoying. It won't damage shields and it has a hardcoded
inaccuracy (comparable to targetMoveError, the code comment is "should
make it weaker against air"...). Shares some of the weirdnesses with the
beamlaser, e.g. being able to penetrate water.

</TD>

</TR>

<TR>

<TD>

Melee (only reachable through WeaponType)

</TD>

<TD>

When it fires it simply damages the target, no ifs or buts. It doesn't
use a projectile and doesn't care about the line of fire. It won't even
report a proper heading and pitch to AimWeapon so if you plan on using
it in 75b2 you have to slave it to another weapon to handle the aiming.
May be useful to be the damage dealer for a cosmetic weapon, i.e. you
slave the Melee to a weapon that does no damage but looks pretty and the
Melee does the damage. Kinda like the weapons in Warcraft and so.

</TD>

</TR>

<TR>

<TD>

MissileLauncher (lineofsight=1 and smoketrail=1)

</TD>

<TD>

Shoots a smoke-emitting projectile. It can use acceleration, etc. The
projectile's lifetime depends on range/maxspeed so a slowly accelerating
missile will fall short. It can also use trajectoryheight to have the
shot arc but that has trouble with aiming at targets higher or lower
than the shooter (see bug report, this REALLY could use some fixing).
Pretty versatile weapon overall, if the laser rendering code was ported
into this we could pretty much axe the LaserCannon completely.

</TD>

</TR>

<TR>

<TD>

Rifle (only reachable through WeaponType)

</TD>

<TD>

An instant hit weapon but an apparently unmaintained one. It has a
hardcoded firing and explosion effect. I wouldn't use it.

</TD>

</TR>

<TR>

<TD>

Shield (isShield=1)

</TD>

<TD>

The shield. Really not much to say about this, the tags are all
documented in the changelog.

</TD>

</TR>

<TR>

<TD>

StarburstLauncher(vlaunch=1)

</TD>

<TD>

Fires a projectile that rises vertically (starts with no velocity) for
<weapontimer> seconds, then turns at a fixed rate towards its target.
The projectile's lifetime depends on its range divided by its max speed
(ignores acceleration) and the weapontimer somehow so the weapon can
fall short depending on how these values are set. This is the only
weapon that can properly perform intercepts and be interceptable. Emits
a smoketrail.

</TD>

</TR>

<TR>

<TD>

TorpedoLauncher (waterweapon=1)

</TD>

<TD>

Fires a projectile that will behave ballistically out of water and like
a missile in water. Since waterweapon=1 is usually set for them they can
fire underwater and they will target underwater units. An aircraft
carrying a TorpedoLauncher is a special case, the thing turns into a
bomb dropper that will spawn a torpedo projectile, probably to get the
whole bomber flight behaviour. Note that the waterweapon tag is also
used to make a weapon fire underwater, independent of its type.

</TD>

</TR>

<TR>

<TD>

CNoWeapon (weaponname is NOWEAPON, not reachable by any tag)

</TD>

<TD>

Apparently a placeholder used when a weapon isn't present. It's not
really a weapondef but generated when the unit demands a NOWEAPON.

</TD>

</TR>

</table>

# Descriptions

<table width=730 border="2" cellpadding="4" cellspacing="0" style="margin: 1em 1em 1em 0; background: #41545c; border: 1px #aaa solid; border-collapse: collapse;">

<TR>

<th>

Variable

</th>

<th>

Description

</th>

<th>

Examples

</Th>

</tr>

<TR>

<TD>

Accuracy

</TD>

<TD>

How accurate a weapon is. A larger number is less accurate. If this tag
is missing entirely, it has perfect accuracy unless its target moves
unexpectedly or there is another accuracy-effecting tag present
(Sprayangle, Targetmoveerror, NovingAccuracy, Wobble). Accuracy is
relative to the distance to the target; for instance, if the target is
very close, even a very high accuracy value will probably still hit. If
a target is very far away, even a very low accuracy value will likely
cause the weapon to miss. Can be any numeric value.

</TD>

<TD>

accuracy=400;

</TD>

</TR>

<TR>

<TD>

AlwaysVisible

</TD>

<TD>

Ignore LOS handling and always draw the weapon effect. Can be 1 or 0.

</TD>

<TD>

alwaysVisible=0;

</TD>

</TR>

<TR>

<TD>

AreaOfEffect

</TD>

<TD>

How large the weapon's impact explosion is. This affects how powerful
the weapon's default impulse strength will be. Currently, BeamLasers
with an AreaOfEffect of 16 or above will deform the ground at their
point of impact regardless of whether it has been told not to. Can be
any numeric value, but should generally be at least 8, regardless of the
type of weapon.

</TD>

<TD>

areaofeffect=192;

</TD>

</TR>

<TR>

<TD>

AvoidFeature

</TD>

<TD>

This makes the weapon avoid features while targeting (the shoot will
still collide with features). Can be 1 or 0.

</TD>

<TD>

avoidFeature=0;

</TD>

</TR>

<TR>

<TD>

AvoidFriendly

</TD>

<TD>

If set to 0 units will not try to avoid friendly units in their line of
fire. Can be 1 or 0.

</TD>

<TD>

avoidFriendly=1;

</TD>

</TR>

<TR>

<TD>

Ballistic

</TD>

<TD>

<font style="color:red">depreciated in 77b1 (use
gravityAffected)</font>
Set to 1 for the weapon to be subjected to gravity, travelling in an arc
through the air, such as cannons. Can be 1 or 0.

</TD>

<TD>

</TD>

</TR>

<TR>

<TD>

BeamDecay

</TD>

<TD>

For BeamLasers, defines the speed of the fadeout (each frame the beam's
intensity is multiplied with that value). Purely visual? Can be between
0 and 1.

</TD>

<TD>

beamDecay=0.9;

</TD>

</TR>

<TR>

<TD>

BeamLaser

</TD>

<TD>

<font style="color:red">depreciated</font>
Used for autodetection of "BeamLaser" weapontypes. You're probably
better off using WeaponType=BeamLaser than this tag. Can be 1 or 0.

</TD>

<TD>

</TD>

</TR>

<TR>

<TD>

BeamTime

</TD>

<TD>

How long to fire the laser before waiting for ReloadTime to start.
Damage is distributed over the duration of the beamtime, and the weapon
will aim to hit the target when the beam is in the middle of its
beamtime (IE using prediction). Can be any numeric value. Defaults to 1.

</TD>

<TD>

beamtime=0.5;

</TD>

</TR>

<TR>

<TD>

BeamTTL

</TD>

<TD>

For BeamLasers, defines the time (in frames) the beam will stay after
being fired. Purely visual. Can be any numeric value.

</TD>

<TD>

beamTtl=10;

</TD>

</TR>

<TR>

<TD>

BeamWeapon

</TD>

<TD>

<font style="color:red">depreciated</font>
Used for autodetection of "LaserCannon" weapontypes. You're probably
better off using WeaponType=LaserCannon than this tag. Can be 1 or 0.

</TD>

<TD>

</TD>

</TR>

<TR>

<TD>

BounceRebound

</TD>

<TD>

The amount of vertical velocity a projectile keeps when it bounces.
Generally .3-1, but 0 for a sticky bomb, or 2 for a flubber bomb.
Defaults to 1

</TD>

<TD>

bouncerebound=.8;

</TD>

</TR>

<TR>

<TD>

BounceSlip

</TD>

<TD>

The amount of horizontal velocity a projectile keeps when it bounces.
Generally .3-1, but 0 for a sticky bomb, or 2 for a flubber bomb.
Defaults to 1

</TD>

<TD>

bounceslip=.8;

</TD>

</TR>

<TR>

<TD>

BurnBlow

</TD>

<TD>

The weapon blows up when it reaches the range the target was at when the
weapon fired. Only works on plasma (WeaponType=Cannon) weapons and
should now work on Missiles. Can be 1 or 0. A common usage is on flak
guns.

</TD>

<TD>

burnblow=1;

</TD>

</TR>

<TR>

<TD>

Burst

</TD>

<TD>

How many shots are in a burst. Must be accompanied by burstrate. Can be
any numeric value.

</TD>

<TD>

burst=3;

</TD>

</TR>

<TR>

<TD>

BurstRate

</TD>

<TD>

How fast the Burst fires. If set much below 0.1, it stops having any
discernable effect.

</TD>

<TD>

burstrate=0.1

</TD>

</TR>

<TR>

<TD>

CameraShake

</TD>

<TD>

How much the camera shakes on impact. (needs the cameraShake widget to
work). Can be any numeric value.

</TD>

<TD>

cameraShake=5;

</TD>

</TR>

<TR>

<TD>

CanAttackGround

</TD>

<TD>

Determines if you can force-fire the weapon at the ground. Used for
stopping exploitation of overshoot and force-firing on cloaked or unseen
units, etc. Can be set to 1 or 0.

</TD>

<TD>

canAttackGround=0

</TD>

</TR>

<TR>

<TD>

CegTag

</TD>

<TD>

CegTag is the tag that emits a custom explosion every frame for a
projectile. Can be used on any weapon to imitate dynamic lighting,
smoke, fire, ball lightning, magic and many other things. Enter the name
of your effect to make it emit once per frame.

</TD>

<TD>

cegtag=MISSILE_SMOKE_FX;

</TD>

</TR>

<TR>

<TD>

Color

</TD>

<TD>

<font style="color:red">depreciated</font>
Use rgbColor instead.

</TD>

<TD>

</TD>

</TR>

<TR>

<TD>

Color2

</TD>

<TD>

<font style="color:red">depreciated</font>
Use rgbColor2 instead.

</TD>

<TD>

</TD>

</TR>

<TR>

<TD>

ColorMap

</TD>

<TD>

Only used by flamethrower. Must be a CColorMap type.

</TD>

<TD>

colorMap=1 0 0 1  0 1 0 1;
(red to green fade)

</TD>

</TR>

<TR>

<TD>

CollideFriendly

</TD>

<TD>

If set to 0 this weapon will not hit friendly units. Can be set to 1 or
0.

</TD>

<TD>

collisionFriendly=1;

</TD>

</TR>

<TR>

<TD>

CollisionSize

</TD>

<TD>

Defines the physical size of projectiles, percentage of size for
flamethrower and absolute value emg, plasma and laser. Can be any
numeric value.

</TD>

<TD>

collisionSize=30;

</TD>

</TR>

<TR>

<TD>

CommandFire

</TD>

<TD>

When ordered to attack ground this weapon will only fire once, rather
than continuously. This does not work when ordered to attack units (It
will continue to fire until the target is dead). If the unit has
CanDgun=1 in its FBI, commandfire will identify that weapon with the
dgun button. The weapon wont fire unless the dgun button is pressed. Can
be set to 1 or 0.

</TD>

<TD>

commandfire=1;

</TD>

</TR>

<TR>

<TD>

CoreThickness

</TD>

<TD>

Thickness of the core of a laser (the part which use rgbcolor2). Can be
any numeric value.

</TD>

<TD>

coreThickness=0.25;

</TD>

</TR>

<TR>

<TD>

Coverage

</TD>

<TD>

The area anti-weapon weapons, like antinukes, will protect. This will be
shown on the minimap as a guide if the weapon is stockpile=1. Can be any
numeric value.

</TD>

<TD>

coverage=1280;

</TD>

</TR>

<TR>

<TD>

CraterBoost

</TD>

<TD>

Adds a constant factor to the terraform the explosion does. Can be any
numeric value. (default 0)

</TD>

<TD>

craterMult=0.1;

</TD>

</TR>

<TR>

<TD>

CraterMult

</TD>

<TD>

Multiplies with the terraform the explosion does. Can be any numeric
value. (default :=impulsFactor)

</TD>

<TD>

craterMult=1.2;

</TD>

</TR>

<TR>

<TD>

CylinderTargeting <font style="color:red">CylinderTargetting deprecated
in 89.0</font>

</TD>

<TD>

If greater than 0, range will be checked in a cylinder instead of a
sphere: half height=unitradius\*cylinderTargeting Defaults to 1 for
Melee type weapons, 0 otherwise. In 0.76b1, does not work with BeamLaser
weapons.([image](http://spring.clan-sy.com/phpbb/viewtopic.php?p=219659#p219659))

</TD>

<TD>

cylinderTargeting=0;

</TD>

</TR>

<TR>

<TD>

Dance

</TD>

<TD>

For missles, unlike wobble it doesn't rotate the missile and it prevents
the missile from going too far off course so a dancing swarm will remain
coherent. Can be any numeric value.

</TD>

<TD>

dance=97;

</TD>

</TR>

<TR>

<TD>

Dropped

</TD>

<TD>

<font style="color:red">depreciated</font>
Used for autodetection of "AircraftBomb" weapontypes. You're probably
better off using WeaponType=AircraftBomb than this tag. Can be 1 or 0.

</TD>

<TD>

dropped=1;

</TD>

</TR>

<TR>

<TD>

Duration

</TD>

<TD>

Length of the beam of BeamWeapon projectiles. Purely visual. Effected by
velocity (faster beam = longer). Can be any numeric value. Used for
rendertype 0 and 7 weapons.

</TD>

<TD>

duration=.5;

</TD>

</TR>

<TR>

<TD>

DynDamageExp

</TD>

<TD>

Exponent of the range damage formula, 0 (the default) disables dynamic
damage. 1 means linear scaling. Only used by BeamLasers and
LightingCannons. Can be any numeric value.
([image](http://spring.clan-sy.com/phpbb/viewtopic.php?p=263438#p263438))

</TD>

<TD>

dynDamageExp=0;

</TD>

</TR>

<TR>

<TD>

DynDamageInverted

</TD>

<TD>

Inverts the damage curve (more damage at far range). Only used by
BeamLasers and LightingCannons. Can be 0 or 1.

</TD>

<TD>

dynDamageInverted=0;

</TD>

</TR>

<TR>

<TD>

DynDamageMin

</TD>

<TD>

Minimum dynamic range damage value. Only used by BeamLasers and
LightingCannons. Can be any numeric value.

</TD>

<TD>

dynDamageMin=0;

</TD>

</TR>

<TR>

<TD>

DynDamageRange

</TD>

<TD>

If set it will use this value in the dynamic range damage formula
instead of the range value from the weapon in the calculation. Only used
by BeamLasers and LightingCannons. Can be any numeric value.

</TD>

<TD>

DynDamageRange=400;

</TD>

</TR>

<TR>

<TD>

EdgeEffectiveness

</TD>

<TD>

Determines what percent of a weapon's maximum damage value will be
applied to units as they are closer to the outer edge of the weapon's
AreaOfEffect. Must have a decimal value between 0 and 1. Default in OTA
was 0, probably the same in Spring.
([image](http://spring.clan-sy.com/phpbb/viewtopic.php?p=251180#p251180))

</TD>

<TD>

edgeEffectiveness=0.25;

</TD>

</TR>

<TR>

<TD>

EnergyPerShot

</TD>

<TD>

Energy used per shot. If the specified amount of energy is not
available, the weapon will not be able to shoot. Can also be used to
specify how much a Stockpile weapon wll cost to build. Can be any
numeric value.

</TD>

<TD>

energypershot=5;

</TD>

</TR>

<TR>

<TD>

ExplosionSpeed

</TD>

<TD>

Explosion animation(?) speed/time. (only used by BeamLaser and
LightingCannon?) default: gd=max(30, DefaultDamage/20);
expSpeed=(8+(gd\*2.5))/(9+(sqrt(gd)\*.7))/2;
Can be any numeric value.

</TD>

<TD>

explosionSpeed=5;

</TD>

</TR>

<TR>

<TD>

FallOffRate

</TD>

<TD>

Rate at which the beamweapon fades out after it goes past its maximum
range. 0 is never fade out, 1 is finish fading out exactly at max range,
the default 0.5 is the previous behaviour. Purely visual.

<TD>

FallOffRate=0.5;

</TD>

</TR>

<TR>

<TD>

FireStarter

</TD>

<TD>

How likely the weapon will set trees on fire. High values make trees
likey to be set on fire, low values make trees likely to just explode or
tip over. Can be any numeric value between 0 and 100.

</TD>

<TD>

fireStarter=75;

</TD>

</TR>

<TR>

<TD>

FireSubmersed

</TD>

<TD>

If set the weapon can fire underwater, if not then not. Use it for
weapons that cannot fire underwater but can hit underwater targets.
Works even for torpedoes. Can be 0 or 1.

</TD>

<TD>

fireSubmersed=1;

</TD>

</TR>

<TR>

<TD>

FixedLauncher

</TD>

<TD>

For missiles, starburst missiles and torpedoes, this makes the
projectile spawn with the orientation of the shooting piece instead of
their normal orientation. The weapon will not properly check if allies
are in the way so make sure you align the launchers in a way that won't
hammer right into your own forces and perhaps use collideFriendly=0.
FixedLauncher conflicts with trajectoryHeight and IMO combining them is
pointless anyway so don't use both on a weapon. Can be 0 or 1.

</TD>

<TD>

fixedLauncher=0;

</TD>

</TR>

<TR>

<TD>

FlameGFXTime

</TD>

<TD>

Makes the flamethrower projectile stay alive as a graphical effect
(doesnt do any damage) after it has reached maxrange. It is defined in
percent, so 1.2 makes it remain 20% beyond maxrange. Can be any numeric
value.

<TD>

flamegfxtime=1.2;

</TD>

</TR>

<TR>

<TD>

FlightTime

</TD>

<TD>

For missile weapons, how long before their engines turn off and they
fall to the ground (becoming essentially ballistic projectiles). Can
cause overshoot exploits if too high, or missiles falling short of their
targets if too low. Can be any numeric value.

</TD>

<TD>

flightTime=10;

</TD>

</TR>

<TR>

<TD>

GroundBounce

</TD>

<TD>

Weather the weapon projectile will bounce on the ground (on land or the
ocean floor). The bounce angle is effected by the slope of the terrain.
For non-water weapons, the projectile will still explode if it hits the
water. Can be 0 or 1, defaults to 0 (off)

</TD>

<TD>

groundbounce=1;

</TD>

</TR>

<TR>

<TD>

Guidance

</TD>

<TD>

<font style="color:red">depreciated</font>
(does nothing)

</TD>

<TD>

</TD>

</TR>

<TR>

<TD>

HardStop

</TD>

<TD>

For LaserCannon, defines if the laser effect stops or fades out. Can be
0 or 1.

</TD>

<TD>

hardStop=0;

</TD>

</TR>

<TR>

<TD>

HeightBoostFactor

</TD>

<TD>

Gives control of cannon range boost from high terrain (more than 1 means
increased range, 0 means the cannon has fixed range regardless of height
difference to target. default is a magic value calculated on weapon
init, based on range tag and theoretical max range.). Can be any numeric
value, including negative ones (\<0 := automatically calculated).

</TD>

<TD>

heightBoostFactor=-1;

</TD>

</TR>

<TR>

<TD>

HeightMod

</TD>

<TD>

Changes the sphere weapon range into an ellipsis. Values above 1.0 mean
the weapon cant shoot as high as it can far, values below 1.0 mean it
can shoot higher than it can far. 0.5 means it can shoot twice as heigh
as far
([image](http://spring.clan-sy.com/phpbb/viewtopic.php?p=219659#p219659)).
Note that this may not work well with beam weapons, as their
minIntensity damage drop off over range is not effected. minIntensity=1
will remove the damage dropoff entirely.

</TD>

<TD>

heightMod=1;

</TD>

</TR>

<TR>

<TD>

ImpulseBoost

</TD>

<TD>

A constant factor added on the weapon's impulsefactor. Can be any
numeric value, including negative ones.

</TD>

<TD>

impulseBoost=0.5;

</TD>

</TR>

<TR>

<TD>

ImpulseFactor

</TD>

<TD>

The multiplier on the weapon's default impulsefactor, which is
determined based on a weapon's default damage and AreaOfEffect. The
impulse of a weapon is how strong of a kinetic force will be applied to
its target or anything near the point of impact. Can be any numeric
value, including negative ones.

</TD>

<TD>

impulsefactor=2.5;

</TD>

</TR>

<TR>

<TD>

Intensity

</TD>

<TD>

Alpha (brighness and washout effect) of the weapon. Can be used on any
rendertype 0, 3, or 4 weapon. Can be any numeric value.

</TD>

<TD>

intensity=1.5;

</TD>

</TR>

<TR>

<TD>

InterceptedByShieldType

</TD>

<TD>

Bitfield representing the types of shields that can intercept this
weapon. The best way to think about this is to think of it as the
resulting binary. Every digit of binary that is set to one means that a
shield with that digit set to one will intercept this weapon, for
instance, the example will result in the weapons being blocked by
shields with types 1 and/or 3. Maxium of 32 unique types. See [Shield
Interception Tag Use](Shield_Interception_Tag_Use "wikilink").

</TD>

<TD>

InterceptedByShieldType=5;

</TD>

</TR>

<TR>

<TD>

Interceptor

</TD>

<TD>

Can intercept missiles with the Targetable (or Cruise?) tag.

</TD>

<TD>

interceptor=1;

</TD>

</TR>

<TR>

<TD>

LargeBeamLaser

</TD>

<TD>

If set to 1 a beamlaser uses an alternate graphics effect. Can be 0 or
1.

</TD>

<TD>

largeBeamLaser=0;

</TD>

</TR>

<TR>

<TD>

LaserFlareSize

</TD>

<TD>

Size of the flare for laser weapons, multiplier for thickness. Can be
set to any numeric value. (default: 15)

</TD>

<TD>

laserFlareSize=15;

</TD>

</TR>

<TR>

<TD>

Leadbonus

</TD>

<TD>

Is multiplied with the unit's experience and added to the lead limit.

</TD>

<TD>

leadbonus=1;

</TD>

</TR>

<TR>

<TD>

LeadLimit

</TD>

<TD>

Limits the maximum distance a unit will lead a target (default is -1
which means infinite).

</TD>

<TD>

leadLimit=1;

</TD>

</TR>

<TR>

<TD>

LineOfSight

</TD>

<TD>

<font style="color:red">depreciated</font>
It is only used to detect the weapontype of ota weapon configs, just set
the weapontype manually and dont use it.

</TD>

<TD>

</TD>

</TR>

<TR>

<TD>

LodDistance

</TD>

<TD>

Minimum camera distance at which the default beamweapon projectile is
simplified to rectangle. Can be set to any numeric value. (default:
1000)

</TD>

<TD>

lodDistance=1000;

</TD>

</TR>

<TR>

<TD>

ManualBombSettings

</TD>

<TD>

For Bombers, use burst and burstrate tags instead of hardcoded values.
Can be set to 1 or 0.

</TD>

<TD>

manualBombSettings=1;

</TD>

</TR>

<TR>

<TD>

MetalPerShot

</TD>

<TD>

Metal used per shot. If the specified amount is not available, the
weapon cannot be fired. Can also be used to specify how much a Stockpile
weapon wll cost to build. Can be set to any numeric value.

</TD>

<TD>

metalpershot=500;

</TD>

</TR>

<TR>

<TD>

MinIntensity

</TD>

<TD>

Beamlaser damage falls off over its range. MinIntensity determines the
minimum amount of damage done. 1=100%, and will thus turn off the damage
falloff entirely. Default is 0.4? Can be set to any numeric value?

</TD>

<TD>

minIntensity=0.1;

</TD>

</TR>

<TR>

<TD>

Model

</TD>

<TD>

The 3DO or S3O model to be used as this weapon's physical
representation. 3DO modesl do not need a .3do extension, but S3O weapon
do.

</TD>

<TD>

model=missile;

</TD>

</TR>

<TR>

<TD>

MovingAccuracy

</TD>

<TD>

A weapon's accuracy while moving. See Accuracy. Can be any numeric
value.

</TD>

<TD>

movingaccuracy=1000;

</TD>

</TR>

<TR>

<TD>

MyGravity

</TD>

<TD>

For ballistic weapons (Cannon and Bomb), it overrides the map gravity if
used. Regular map gravity is around 0.2.

</TD>

<TD>

myGravity=0.2;

</TD>

</TR>

<TR>

<TD>

NoExplode

</TD>

<TD>

Whether or not the weapon will expire on impact or continue. An example
is the d-gun. Note that these weapons will do damage every single frame
they are inside the hitsphere of an object, underground or under water,
massively multiplying their damage. Can be set to 1 or 0.

</TD>

<TD>

noexplode=1;

</TD>

</TR>

<TR>

<TD>

NoSelfDamage

</TD>

<TD>

This tag doesnt work. There is a kludgey gadget that can be used in its
place. Theoretically, the weapon will not damage the unit that fired it.
For instance, a nuke silo could shoot itself and not take any damage.
Can be set to 1 or 0.

</TD>

<TD>

noselfdamage=1;

</TD>

</TR>

<TR>

<TD>

NumBounce

</TD>

<TD>

The maximum number of times a weapon will bounce. -1 for infinite.
Defaults to -1

</TD>

<TD>

numbounce=5;

</TD>

</TR>

<TR>

<TD>

Paralyzer

</TD>

<TD>

If active, this weapon will not cause any damage to its target, but will
instead paralyze (aka EMP). The default damage value of a weapon with
this active will be applied to the target's HP; once the HP is
overwhelmed, it will be paralyzed. Can be set to 1 or 0.

</TD>

<TD>

paralyzer=1;

</TD>

</TR>

<TR>

<TD>

ParalyzeTime

</TD>

<TD>

On Paralyzer weapons, determines the maximum length of time the target
will be paralyzed (In seconds?). The timer is refreshed every time the
target is hit by the weapon. Can be set to any numerical value.

</TD>

<TD>

paralyzetime=10;

</TD>

</TR>

<TR>

<TD>

PredictBoost

</TD>

<TD>

How much should the weapon predict unit speeds (similar to
targetMoveError). Default 0 for non-burnblow, 0.5 for burnblow weapons.
Can be set to any numerical value (0.0-1.0).

</TD>

<TD>

predictBoost=1;

</TD>

</TR>

<TR>

<TD>

Projectiles

</TD>

<TD>

The weapon fires this many projectiles at once (shotgun style). Make
sure you put them on different trajectories somehow (sprayangle or
different firepoints) because otherwise they'll all be clumped in one
shot. Works well combined with bursts. Can be set to any integer value.

</TD>

<TD>

projectiles=1;

</TD>

</TR>

<TR>

<TD>

ProximityPriority

</TD>

<TD>

Acts as a multiplier for the distance to the target in the priority
calculation. Note that negative values make weapons prefer distant
targets. Can be set to any numerical value.

</TD>

<TD>

proximityPriority=1;

</TD>

</TR>

<TR>

<TD>

PulseSpeed

</TD>

<TD>

On LargeBeamLaser, how fast the pulsating effect at the beam start is.
Can be set to any numerical value.

</TD>

<TD>

pulseSpeed=15;

</TD>

</TR>

<TR>

<TD>

Range

</TD>

<TD>

The maximum range of the weapon. If set to noexplode, the weapon will
disappear after this range has been met. If set to burnblow, the weapon
will explode after this range has been met. Can be set to any numerical
value.

</TD>

<TD>

range=750;

</TD>

</TR>

<TR>

<TD>

ReloadTime

</TD>

<TD>

The amount of time between shots. If a unit is paralyzed, this stops
counting down. Can be set to any numerical value.

</TD>

<TD>

reloadtime=3.5;

</TD>

</TR>

<TR>

<TD>

Rendertype

</TD>

<TD>

<font style="color:red">depreciated</font>
Used for auto detection of ota weapontypes.

</TD>

<TD>

</TD>

</TR>

<TR>

<TD>

RGBColor

</TD>

<TD>

The color of the rendertype 0, 3, 4, 7 weapon, specified in
RED_GREEN_BLUE format.

</TD>

<TD>

rgbcolor=1 0.3 1; - this would make evul-purple

</TD>

</TR>

<TR>

<TR>

<TD>

RGBColor2

</TD>

<TD>

The color at the core of a rendertype 0 (laser) weapon. Specified the
same as above. Defaults to white.

</TD>

<TD>

RGBColor2=0 1 0; - this would make a weird green middle for the
evul-purple laser

</TD>

</TR>

<TR>

<TD>

ScrollSeed

</TD>

<TD>

Only used by LargeBeamLaser. How fast the beam apears to be moving
towards it target. Can be set to any numerical value.

</TD>

<TD>

scrollSeed=1;

</TD>

</TR>

<TR>

<TD>

Selfprop

</TD>

<TD>

<font style="color:red">depreciated</font>
(does nothing)

</TD>

<TD>

</TD>

</TR>

<TR>

<TD>

Size

</TD>

<TD>

Defines the visible size of projectiles. Can be set to any numerical
value. Default size is 2 + min(damage / 400, areaOfEffect / 10).

</TD>

<TD>

size=10;

</TD>

</TR>

<TR>

<TD>

SizeGrowth

</TD>

<TD>

Defines how fast flame projectiles will grow in size. Can be set to any
numerical value.

</TD>

<TD>

sizegrowth=0.6;

</TD>

</TR>

<TR>

<TD>

SmokeTrail

</TD>

<TD>

Does the projectile leave a smoke trail or not. Can be set to 1 or 0.

</TD>

<TD>

smoketrail=1;

</TD>

</TR>

<TR>

<TD>

SoundHit

</TD>

<TD>

The sound made when the weapon hits. Must reference a .wav file in the
.\\Sounds directory. <span class="warning">Deprecated in 89.0, use
SoundHit{Dry,Wet}</span>

</TD>

<TD>

soundhit=emghit;

</TD>

</TR>

<TR>

<TD>

SoundHitDry

</TD>

<TD>

The sound made when the weapon hits land. Must reference a .wav file in
the .\\Sounds directory.

</TD>

<TD>

soundhit=emghit;

</TD>

</TR>

<TR>

<TD>

SoundHitWet

</TD>

<TD>

The sound made when the weapon hits water. Must reference a .wav file in
the .\\Sounds directory.

</TD>

<TD>

soundhit=emghitwater;

</TD>

</TR>

<TR>

<TD>

SoundHitVolume

</TD>

<TD>

Can be any numerical value between 0 and 1.

</TD>

<TD>

soundhitvolume=0.5;

</TD>

</TR>

<TR>

<TD>

SoundStart

</TD>

<TD>

The sound made when the weapon begins to fire. Will fire only once if
the weapon is shot in a burst. Must reference a .wav file in the
.\\Sounds directory.

</TD>

<TD>

soundstart=emgfire;

</TD>

</TR>

<TR>

<TD>

SoundStartVolume

</TD>

<TD>

Can be any numerical value between 0 and 1.

</TD>

<TD>

soundstartvolume=0.5;

</TD>

</TR>

<TR>

<TD>

SoundTrigger

</TD>

<TD>

If active, the weapon will sound every time a shot is fired in a burst
sequence. Can be set to 1 or 0.

</TD>

<TD>

soundtrigger=1;

</TD>

</TR>

<TR>

<TD>

SprayAngle

</TD>

<TD>

How wide the the angle of a burst from a burst weapon can be. Very
similar to Accuracy, except that sprayangle effects each projectile in a
burst, while Accuracy does not.

</TD>

<TD>

sprayangle=1024;

</TD>

</TR>

<TR>

<TD>

StartVelocity

</TD>

<TD>

The starting speed of the weapon as it is first fired. Only applicable
to weapons that can accelerate.

</TD>

<TD>

startvelocity=200;

</TD>

</TR>

<TR>

<TD>

Stockpile

</TD>

<TD>

Can this weapon be stockpiled, for instance like a nuke launcher. Can be
set to 1 or 0.

</TD>

<TD>

stockpile=1;

</TD>

</TR>

<TR>

<TD>

StockpileTime

</TD>

<TD>

Time it takes to create one unit of ammunition (default is weapon's
reload time).

</TD>

<TD>

stockpiletime=10;

</TD>

</TR>

<TR>

<TD>

SubMissile

</TD>

<TD>

For TorpedoLaunchers, if set to 1 the torpedo will travel outside of
water (But still behave like a torpedo, IE, falling with slower gravity
etc). It will not emit a smoketrail. When fired from a plane it will
behave the same way but the plane will probably be considered a fighter,
not a bomber. Can be set to 1 or 0.

</TD>

<TD>

subMissile=0;

</TD>

</TR>

<TR>

<TD>

SweepFire

</TD>

<TD>

If 1 (default 0) it will make the weapon continue firing while it aims
for a new target. Only works on continous beam lasers currently. Doesnt
seem to work very well at all. Can be set to 1 or 0.

</TD>

<TD>

SweepFire=1;

</TD>

</TR>

<TR>

<TD>

TargeBorder

</TD>

<TD>

If nonzero, targeting units will TryTarget at the edge of collision
sphere (radius\*tag_value, \[-1;1\]) instead of its centre. Can be set
between -1 and 1. Defaults to 1 for Melee type weapons, 0 otherwise.
([image](http://spring.clan-sy.com/phpbb/viewtopic.php?p=219659#p219659))

</TD>

<TD>

targetBorder=1;

</TD>

</TR>

<TR>

<TD>

Targetable

</TD>

<TD>

If active, the weapon will be automatically targeted by any Interceptor
weapons.

</TD>

<TD>

targetable=1;

</TD>

</TR>

<TR>

<TD>

TargetMoveError

</TD>

<TD>

The degree to which a weapon's aiming will fail to keep up with its
target's movement. If set very low or not set at all, a weapon will lead
its target and almost always hit unless there's a lot of micromanagement
on the part of the person controlling the target. If set too high (about
0.3 or above), the weapon will have a lot of difficulty even tracking
its target enough to get a shot off. Can probably only be set between 0
and 1. Beyond 1, the weapon would be virtually useless.

</TD>

<TD>

targetmoveerror=0.15;

</TD>

</TR>

<TR>

<TD>

Thickness

</TD>

<TD>

Thickness of a beamweapon or beamlaser, default is 2. Can be set to any
numerical value.

</TD>

<TD>

thickness=4;

</TD>

</TR>

<TR>

<TD>

TileLength

</TD>

<TD>

Only used by LargeBeamLaser. Defines the length before the texture used
is repeated (tiled).

</TD>

<TD>

tileLength=4;

</TD>

</TR>

<TR>

<TD>

ToAirWeapon

</TD>

<TD>

If active, the weapon will only be capable of targeting units with
category=VTOL. Also forbids the weapon from attacking ground. Prettymuch
the same as an OnlyTargetCategory + CanAttackGround = 0? Can be set to 0
or 1.

</TD>

<TD>

toairweapon=1;

</TD>

</TR>

<TR>

<TD>

Tolerance

</TD>

<TD>

The amount to which the weapon's "real" aim can be off while the weapon
will still be able to fire accurately at the target. For some weapons
(Fighters, Fixedlaunchers) this only determines in what arc the unit
will fire, the weapon is still fired forwards and will miss unless it
has tracking. Can be set to any numerical value.

</TD>

<TD>

tolerance=1500;

</TD>

</TR>

<TR>

<TD>

Tracks

</TD>

<TD>

If the missile tracks a moving target. Can be set to 1 or 0.

</TD>

<TD>

tracks=1;

</TD>

</TR>

<TR>

<TD>

TrajectoryHeight

</TD>

<TD>

The height of the arc of a missile weapon. It is useful for compensating
for mountains or debris. Is relative to the weapons speed (Higher speed,
higher arc) and the range the weapon is firing at (Lower range lower
arc). Requires Guidance and Turnrate to hit its target when over 1.

</TD>

<TD>

trajectoryheight=0.8;

</TD>

</TR>

<TR>

<TD>

Turnrate

</TD>

<TD>

How fast a guided weapon can turn. Can be any numerical value between 0
and 64000. If set to 0, the weapon can't turn at all, if set to 64000,
the weapon can literally defy all known physics and turn 180 degrees in
a fraction of a second. This is relative to a weapon's velocity; a
weapon with a very low velocity (\~200) wouldn't need a very high
turnrate to keep up with a fighter, although it would probably never
catch it because of its slow speed. A weapon with a very high velocity
(\~1000) would need a very high value in order to be able to hit targets
that turn suddenly.

<TD>

turnrate=32000;

</TD>

</TR>

<TR>

<TD>

Turret

</TD>

<TD>

Set to 1 if weapon is used by a turret that rotates. Set to 0 if weapon
is forward firing, ie, has no rotating turret piece.

</TD>

<TD>

turret=1;

</TD>

</TR>

<TR>

<TD>

TwoPhase

</TD>

<TD>

<font style="color:red">depreciated</font>
Unused in 76b1 and 77b1\!

</TD>

<TD>

</TD>

</TR>

<TR>

<TD>

VLaunch

</TD>

<TD>

<font style="color:red">depreciated</font>
Used to autodetect "StarburstLauncher" weapontypes. Might as well use
Weapontype=StarburstLauncher.

</TD>

<TD>

</TD>

</TR>

<TR>

<TD>

WaterBounce

</TD>

<TD>

Weather the weapon projectile will bounce on the surface of the water.
Can be 0 or 1, defaults to 0 (off)

</TD>

<TD>

waterbounce=1;

</TD>

</TR>

<TR>

<TD>

WaterWeapon

</TD>

<TD>

Determines if the weapon can pass through water, fire underwater (though
FireSubmersed can change this) and target underwater units. Some
weapontypes (Beamlasers, Lightning) can pass through water anyway
(players can exploit this with force-firing), but will not auto-fire at
underwater targets without this tag. Used for Torpedo weapontype
auto-detection, so set the Weapontype manually to use for any other
weapon type. Can be set to 1 or 0.

</TD>

<TD>

waterweapon=1;

</TD>

</TR>

<TR>

<TD>

WeaponAcceleration

</TD>

<TD>

Tells the weapon how fast it should accelerate from its StartVelocity to
its actual WeaponVelocity. Increases the weapon's velocity every second
by the amount specified. Can be any numerical value.

</TD>

<TD>

weaponacceleration=50;

</TD>

</TR>

<TR>

<TD>

WeaponTimer

</TD>

<TD>

For StarburstLauncher, how long until the weapon will travel before
guidance takes effect. The weapon will turn to actually go towards its
target after the specified number of seconds has expired. Can be set to
any numerical value.

</TD>

<TD>

weapontimer=5;

</TD>

</TR>

<TR>

<TD>

WeaponVelocity

</TD>

<TD>

The speed the weapon moves after being fired. If StartVelocity is lower
than this number, the weapon will increase speed to its WeaponVelocity
at the rate specified by its WeaponAcceleration.

</TD>

<TD>

weaponvelocity=800;

</TD>

</TR>

<TR>

<TD>

Wobble

</TD>

<TD>

The amount that a missile will wobble off-course. Requires TurnRate.
Turnrate will wrestle with wobble to keep the weapon on course, so
wobble must be high enough to compensate to have any effect. Can be set
to any numerical value between 0 and 64000.

</TD>

<TD>

wobble=15000;

</TD>

</TR>

</table>

NOTE: Variables that are defined by either a 1 or a 0 are BOOLEAN, where
1 means TRUE and 0 means FALSE.

NOTE 2: "Any numerical value" for things that relate to angles really
means any value between 0 and 64,000 since that's between 0 and 360
degrees in spring measurement. Setting it higher than 64,000 will bring
it 'full circle' so to speak.


# Texture Tags

<center>

<table width=500 border="2" cellpadding="4" cellspacing="0" style="margin: 1em 1em 1em 1em; background: #41545c; border: 1px #aaa solid; border-collapse: collapse;">

<TR>

<th>

Weapon

</th>

<th>

Used Texture Tags

</th>

</tr>

<TR>

<TD>

AircraftBomb

</TD>

<TD>

texture1 = projectile

</TD>

</TR>

<TR>

<TD>

BeamLaser

</TD>

<TD>

texture1 = beam
texture2 = beamend
texture3 = flare

</TD>

</TR>

<TR>

<TD>

Cannon

</TD>

<TD>

texture1 = projectile

</TD>

</TR>

<TR>

<TD>

EmgCannon

</TD>

<TD>

texture1 = projectile

</TD>

</TR>

<TR>

<TD>

FlameThrower

</TD>

<TD>

texture1 = flame

</TD>

</TR>

<TR>

<TD>

LargeBeamLaser

</TD>

<TD>

texture1 = beam
texture2 = beamend
texture3 = muzzle
texture4 = flare

</TD>

</TR>

<TR>

<TD>

LaserCannon

</TD>

<TD>

texture1 = beam
texture2 = beamend

</TD>

</TR>

<TR>

<TD>

LightingCannon

</TD>

<TD>

texture1 = beam

</TD>

</TR>

<TR>

<TD>

MissileLauncher

</TD>

<TD>

texture1 = flare
texture2 = smoketrail

</TD>

</TR>

<TR>

<TD>

Shield

</TD>

<TD>

texture1 = shield

</TD>

</TR>

<TR>

<TD>

StarburstLauncher

</TD>

<TD>

texture1 = flare
texture2 = smoketrail
texture3 = flame

</TD>

</TR>

<TR>

<TD>

TorpedoLauncher

</TD>

<TD>

texture1 = projectile

</TD>

</TR>

</TABLE>

</center>

NOTE: All textures need to be \`atlased\`. So you have to define them in
the **resources.tdf** and use the reference name in the texture tags.


# Cannon (Plasma) Visuals

<table width=730 border="2" cellpadding="4" cellspacing="0" style="margin: 1em 1em 1em 0; background: #41545c; border: 1px #aaa solid; border-collapse: collapse;">

<TR>

<th>

Variable

</th>

<th>

Description

</th>

<th>

Examples

</Th>

</tr>

<TR>

<TD>

AlphaDecay

</TD>

<TD>

How much a plasma particle is more transparent than the previous
particle. Can be set to any numerical value. (default: 1)

</TD>

<TD>

AlphaDecay=0.95;

</TD>

</TR>

<TR>

<TD>

NoGap

</TD>

<TD>

If set to 1, the distance between plasma particles is proportional to
the size of the two particles. If set to 0, the distance between plasma
particles will be proportional to the size of the first particle. Can be
set to 1 or 0. (default: 1)

</TD>

<TD>

NoGap=0;

</TD>

</TR>

<TR>

<TD>

Separation

</TD>

<TD>

Distance between each plasma particle. Can be set to any number value.
(default: 1)

</TD>

<TD>

Separation=5;

</TD>

</TR>

<TR>

<TD>

SizeDecay

</TD>

<TD>

How much a plasma particle is smaller than the previous within the same
plasma shot. Can be set to any numerical value. (default: 0)

</TD>

<TD>

SizeDecay=0.2;

</TD>

</TR>

<TR>

<TD>

Stages

</TD>

<TD>

Number of particles used in one plasma shot. Can be set to any number
value. (default: 5)

</TD>

<TD>

Stages=20;

</TD>

</TR>

</table>




# Shield/Repulsor Descriptions

<table width=730 border="2" cellpadding="4" cellspacing="0" style="margin: 1em 1em 1em 0; background: #41545c; border: 1px #aaa solid; border-collapse: collapse;">

<TR>

<th>

Variable

</th>

<th>

Description

</th>

<th>

Examples

</Th>

</tr>

<TR>

<TD>

ExteriorShield

</TD>

<TD>

If set to 1, the shield/repulsor will not have any effect on weapons
fired from within its field. Can be 1 or 0.

</TD>

<TD>

exteriorshield=1;

</TD>

</TR>

<TR>

<TD>

IsShield

</TD>

<TD>

If set to 1, this "weapon" is no longer a weapon, is now a repulsor or a
shield, based on the other properties given to it. Can be 1 or 0.

</TD>

<TD>

isshield=1;

</TD>

</TR>

<TR>

<TD>

ShieldAlpha

</TD>

<TD>

How clearly visible the shield is, if you have VisibleShield turned on.
Value is between 0 and 1.

</TD>

<TD>

shieldalpha=0.4;

</TD>

</TR>

<TR>

<TD>

ShieldEnergyUse

</TD>

<TD>

The amount of energy used to repulse or destroy weapons. Will be used
constantly while the weapon is in its area of effect if it is a
repulsor, will be used only once on impact if it is a shield.

</TD>

<TD>

shieldenergyuse=1500;

</TD>

</TR>

<TR>

<TD>

ShieldForce

</TD>

<TD>

The force applied to weapons, an arbitrary number. Set to 1, it will not
deflect very well. Only for use on repulsor-type. Can be set to any
numerical value.

</TD>

<TD>

shieldforce=1.75;

</TD>

</TR>

<TR>

<TD>

ShieldBadColor

</TD>

<TD>

The color the shield is when it is at 0% strength, if you have
VisibleShield turned on. Defined in R G B format.

</TD>

<TD>

shieldbadcolor=0 1 0;

</TD>

</TR>

<TR>

<TD>

ShieldGoodColor

</TD>

<TD>

The color the shield is when it is at 100% strength, if you have
VisibleShield turned on.

</TD>

<TD>

shieldgoodcolor=1 0 0;

</TD>

</TR>

<TR>

<TD>

ShieldInterceptType

</TD>

<TD>

Bitfield representing the types of weapons that this shield can
intercept. The best way to think about this is to think of it as the
resulting binary. Every digit of binary that is set to one means that a
weapon with that digit set to one will be intercepted by this shield,
for instance, the example will result in the shield blocking weapons
with types 2 and/or 3. Maxium of 32 unique types. See [Shield
Interception Tag Use](Shield_Interception_Tag_Use "wikilink").

</TD>

<TD>

ShieldInterceptType=6;

</TD>

</TR>

<TR>

<TD>

ShieldMaxSpeed

</TD>

<TD>

The maximum speed the repulsor will push weapons away at. Only for use
on repulsor-type. Can be set to any numerical value.

</TD>

<TD>

shieldmaxspeed=400;

</TD>

</TR>

<TR>

<TD>

ShieldPower

</TD>

<TD>

How much "power" a shield can store. "Power" is not the same as energy;
think of it as the shield/repulsor's private battery source. It can be
drained completely by defending against weapons, even if you have lots
of energy. *Power is drained by the affected weapons damage.* Can be set
to any numerical value.

</TD>

<TD>

shieldpower=1000;

</TD>

</TR>

<TR>

<TD>

ShieldPowerRegen

</TD>

<TD>

How quickly the shield regenerates its "power", even when under attack.
Regenerates the amount specified every second. Can be set to any
numerical value.

</TD>

<TD>

shieldpowerregen=25;

</TD>

</TR>

<TR>

<TD>

ShieldPowerRegenEnergy

</TD>

<TD>

How much energy is required to keep the shield regenerating its "power".
For instance, you might have it set so that 100 units of energy are
necessary for every 25 units of "power".

</TD>

<TD>

shieldpowerregenenergy=100;

</TD>

</TR>

<TR>

<TD>

ShieldRadius

</TD>

<TD>

Defines the size of the area the shield/repulsor protects. Can be set to
any numerical value.

</TD>

<TD>

shieldradius=500;

</TD>

</TR>

<TR>

<TD>

ShieldRepulsor

</TD>

<TD>

If set to 1, the "shield"-type weapon will repulse projectiles. If set
to 0, it will destroy them. Can be set to 1 or 0.

</TD>

<TD>

shieldrepulsor=1;

</TD>

</TR>

<TR>

<TD>

ShieldStartingPower

</TD>

<TD>

If set the shield starts with this much power instead of 0. Can be set
to any numerical value.

</TD>

<TD>

shieldStartingPower=100;

</TD>

</TR>

<TR>

<TD>

SmartShield

</TD>

<TD>

If set to 1, the shield/repulsor will not affect owned/allied weapons.
Can be set to 1 or 0.

</TD>

<TD>

smartshield=1;

</TD>

</TR>

<TR>

<TD>

VisibleShield

</TD>

<TD>

If set to 1, the shield will be visible. Only for use on shield-type.
Can be set to 1 or 0.

</TD>

<TD>

visibleshield=1;

</TD>

</TR>

<TR>

<TD>

VisibleShieldHitFrames

</TD>

<TD>

Numbers of frames how long the shield should be visible after it got hit
(the alpha value fades after the hit). Can be set to any numerical
value. (default: 0 frames)

</TD>

<TD>

visibleShieldHitFrames=5;

</TD>

</TR>

<TR>

<TD>

VisibleShieldRepulse

</TD>

<TD>

If set to 1, the repulsing effect will be visible. Only for use on
repulsor-type. Can be set to 1 or 0.

</TD>

<TD>

visibleshieldrepulse=1;

</TD>

</TR>

</table>

</span>