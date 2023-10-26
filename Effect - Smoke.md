# Effect - Smoke

## Module Description
An updated version of Bohemia's "Smoke" module. It now functions in the 3DEN editor allowing creators to preview the particles in real-time. Delete the module object mid mission to destroy the emitter.

## Module Arguments
### Color Red|Green|Blue
<em>The RGB color values for the fire particles.</em>

Accepts: Positive Float Between 0 and 1

Default: 0.5

### Effect Size
<em>Size of the emitter over its lifetime.</em>

Accepts: Positive Float

Default: 1

### Particle Density
<em>How fast new particles are created.</em>

Accepts: Positive Float

Default: 10

### Particle Time
<em>The time each particle lasts.</em>

Accepts: Positive Float

Default: 60

### Particle Size
<em>The size of each particle created.</em>

Accepts: Positive Float

Default: 1

### Particle Expansion
<em>The amount the particle expands away from center over its lifetime.</em>

Accepts: Non-Negative Float

Default: 1

#### Particle Speed
<em>The speed of a particle's rise.</em>

Accepts: Non-Negative Float

Default: 1

### Particle Lifting
<em>How much lift is given to each particle.</em>

Accepts: Non-Negative Float

Default: 1

### Wind Effect
<em>How much wind affects each particle</em>

Accepts: Non-Negative Float

Default: 1

## Sync
### Accepted Objects
- Trigger (Optional)

![](https://github.com/hypoxia125/Modules-Enhanced/wiki/img/EffectSmoke-Sync.png)

## Trigger Effects
### Activated
Activation of the synced trigger activates the module and creates the particle emitter.

### Deactivated
None