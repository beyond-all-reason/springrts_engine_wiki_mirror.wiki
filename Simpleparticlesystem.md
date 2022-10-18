**Propertiers for SimpleParticleSystem:**

  - **float3 pos**
    Position of the particle system emmiter.



<li>

**[AtlasedTexture](AtlasedTexture "wikilink") texture**
Texture for the particles.

</li>



<li>

**float3 emitVector**
Vector that describes the direction of the particles, this is then
modified by the rotation propertiers.

</li>



<li>

**[CColorMap](CColorMap "wikilink") colorMap**
Colormap describing the colors of the particles during their lifetime.

</li>



<li>

**float3 gravity**
Vector force applied to the particles every frame.

</li>



<li>

**float airdrag**
Constant multiplier on the particle each frame, a value of 1.0 means the
particles will keep their current momentum, a value bellow 1 and they
will slow down each frame.

</li>



<li>

**float particleLife**
Life of the particles in frames.

</li>



<li>

**float particleLifeSpread**
Random number between 0 and particleLifeSpread added to particleLife.

</li>



<li>

**int numParticles**
Number of particles that will be spawned.

</li>



<li>

**float particleSpeed**
Initial speed of the particles.

</li>



<li>

**float particleSpeedSpread**
Random number between 0 and particleSpeedSpread added to particleSpeed.

</li>



<li>

**float particleSize**
Size of the particles.

</li>



<li>

**float particleSizeSpread**
Random number between 0 and particleSizeSpread added to particleSize.

</li>



<li>

**float sizeGrowth**
Size added to particles each frame.

</li>



<li>

**float sizeMod**
Size frame multiplier.

</li>



<li>

**float emitRot**
Rotation in degree from emitVector that particles will be spawned from,
a value of 90 will emmit particles in a plane perpendicular to the
emitVector.

</li>



<li>

**float emitRotSpread**
Random number between 0 and emitRotSpread added to emitRot, a value of
180 will make the particles spawn in a full sphere.

</li>



<li>

**bool directional**
If the particles should be oriented to point at the direction of their
velocity.

</li>



</ul>