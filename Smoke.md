# Smoke

**Editor class:** `MEH_ModuleEffectSmoke`

Creates a configurable smoke particle effect.

## Setup

Place at the smoke source and tune class, color, lifetime, density, size, wind and lifting. A trigger may delay activation.

If no trigger is synchronized, trigger-capable modules generally initialize immediately; when linked, activation is controlled by the trigger.

## Editor attributes

| Editor attribute | Purpose | Default |
| --- | --- | --- |
| Smoke Class | Preset smoke class to modify Options: 0 = Default, 1 = Oil - Small, 2 = Oil - Medium, 3 = Oil - Large, 4 = Wood - Small, 5 = Wood - Medium, 6 = Wood - Large. | `0 (Default)` |
| Color - Red | Value: 0-1 | `0.5` |
| Color - Green | Value: 0-1 | `0.5` |
| Color - Blue | Value: 0-1 | `0.5` |
| Color - Alpha | Value: 0-1 | `0.5` |
| Effect Size | Size of the emitter over its lifetime.  Number > 0 | `1` |
| Particle Density | How fast new particles are created.  Number > 0 | `10` |
| Particle Time | The time each particle lasts.  Number > 0 | `60` |
| Particle Size | The size of each particle created.  Number > 0 | `1` |
| Particle Expansion | Amount each particle expands from the center. Number >= 0. | `1` |
| Particle Speed | The speed of a particle.  Number >= 0 | `1` |
| Particle Lifting | How much lift to give to each particle.  Number >= 0 | `1` |
| Wind Effect | How much does wind effect the particle.  Number >= 0 | `1` |

## Module properties

- `isGlobal = 2`
- `isTriggerActivated = 1`
- `isDisposable = 1`
- `is3DEN = 1`

See [[Module Properties]] for the meaning of these config flags.
