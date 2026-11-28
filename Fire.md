# Fire

**Editor class:** `MEH_ModuleEffectFire`

Creates a local fire particle and light effect.

## Setup

Place at the effect location; adjust color, size, density and damage. A synchronized trigger can defer activation.

If no trigger is synchronized, trigger-capable modules generally initialize immediately; when linked, activation is controlled by the trigger.

## Editor attributes

| Editor attribute | Purpose | Default |
| --- | --- | --- |
| Color - Red | Value: 0-1 | `0.5` |
| Color - Green | Value: 0-1 | `0.5` |
| Color - Blue | Value: 0-1 | `0.5` |
| Fire Damage | Core Intensity: 0.6*Value Core Distance: 0.25*Value Damage Time: 0.1  Number >= 0 | `1` |
| Effect Size | Size of the emitter over its lifetime.  Number > 0 | `1` |
| Particle Density | How fast new particles are created.  Number > 0 | `25` |
| Particle Time | The time each particle lasts.  Number > 0 | `0.6` |
| Particle Size | The size of each particle created.  Number > 0 | `1` |
| Particle Speed | The speed of a particles rise.  Number >= 0 | `1` |
| Particle Orientation | Direction of the particle.  Number | `0` |

## Module properties

- `isGlobal = 2`
- `isTriggerActivated = 1`
- `isDisposable = 1`
- `is3DEN = 1`

See [[Module Properties]] for the meaning of these config flags.
