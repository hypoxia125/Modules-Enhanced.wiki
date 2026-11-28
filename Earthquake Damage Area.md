# Earthquake Damage Area

**Editor class:** `MEH_ModuleEarthquakeDamageArea`

Limits which nearby object categories may take earthquake damage.

## Setup

Resize its editor area to control the affected region. Place and size this area, choose affected categories, and sync it to an [[Earthquake Epicenter]]. It is an area definition, not a standalone earthquake.

## Editor attributes

| Editor attribute | Purpose | Default |
| --- | --- | --- |
| Mission Buildings | Add user placed buildings to the list of damage/destroyed buildings in this area. | `true` |
| Terrain Buildings | Add terrain buildings to the list of damage/destroyed buildings in this area. | `true` |
| Terrain Walls | Add terrain walls to the list of damage/destroyed buildings in this area.  **RESOURCE INTENSIVE** | `false` |
| Terrain Trees | Add terrain trees to the list of damage/destroyed buildings in this area.  **RESOURCE INTENSIVE** | `false` |
| Terrain Powerlines | Add terrain powerlines to the list of damage/destroyed buildings in this area. | `false` |

## Module properties

- `isGlobal = 0`
- `isTriggerActivated = 0`
- `isDisposable = 1`
- `is3DEN = 1`

See [[Module Properties]] for the meaning of these config flags.
