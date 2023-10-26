# Effect - Fire

## Module Description:
An updated version of Bohemia's "Fire" module. It now functions in the 3DEN editor allowing creators to preview the particles in real-time. Delete the module object mid mission to destroy the emitter.

## Module Arguments:

#### Color Red|Green|Blue
<em>The RGB color values for the fire particles.</em>

Accepts: Positive Float Between 0 and 1

Default: 0.5

#### Fire Damage
<em>Damage applied when unit is standing in fire.</em>

<em>Core Intensity: 0.6 * Value

Core Distance: 0.25 * Value

Damage Time: 0.1</em>

Accepts: Positive Float

#### Effect Size
<em>Size of the emitter over its lifetime.</em>

Accepts: Positive Float

Default: 1

#### Particle Density
<em>How fast new particles are created.</em>

Accepts: Positive Float

Default: 25

#### Particle Time
<em>The time each particle lasts.</em>

Accepts: Positive Float

Default: 0.6

#### Particle Size
<em>The size of each particle created.</em>

Accepts: Positive Float

Default: 1

#### Particle Speed
<em>The speed of a particle's rise.</em>

Accepts: Non-Negative Float

Default: 1

#### Particle Orientation
<em>The direction of the particle's orientation.</em>

Accepts: Non-Negative Float

Default: 0

## Sync
#### Accepted Objects:
- Trigger

![](https://github.com/hypoxia125/Modules-Enhanced/wiki/img/EffectFire-Sync.png)

## Trigger Effects
#### Activation
Activation of the trigger will activate the module and create the fire emitter.

#### Deactivation
None