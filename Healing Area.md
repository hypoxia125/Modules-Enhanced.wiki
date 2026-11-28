# Healing Area

**Editor class:** `MEH_ModuleHealingArea`

Heals qualifying units inside an editor-defined area.

## Setup

Resize the module's area, set the healing rate, and choose whether to display map and 3D markers. The module heals infantry in the area; it does not integrate with ACE Medical.

## Editor attributes

| Editor attribute | Purpose | Default |
| --- | --- | --- |
| Affected Units | Selects which units are healed. Currently supports foot soldiers. | `0 (Foot Soldiers)` |
| Healing Rate | Healing percent per second. | `0.10` |
| Show Area Marker | Show the healing area on the map. | `true` |
| Show Area in 3D | Show the healing area's boundary in the game world. | `true` |

## Module properties

- `isGlobal = 0`
- `isTriggerActivated = 0`
- `isDisposable = 1`
- `is3DEN = 1`

See [[Module Properties]] for the meaning of these config flags.
