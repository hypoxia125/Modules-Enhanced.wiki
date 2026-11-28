# Register Teleporter

**Editor class:** `MEH_ModuleRegisterTeleporter`

Registers an object as a teleporter endpoint for a selected side.

## Setup

Sync exactly one non-infantry object to each module (or let the module create a flag). Place at least two endpoints and choose names, side, direction and travel time.

If no trigger is synchronized, trigger-capable modules generally initialize immediately; when linked, activation is controlled by the trigger.

## Editor attributes

| Editor attribute | Purpose | Default |
| --- | --- | --- |
| Name | Name | `` |
| Side | What side can access this teleporter? Options: 0 = Opfor, 1 = Blufor, 2 = Independent, 3 = Civilian. | `1 (Blufor)` |
| Bi-Directional | Can the teleporter be traveled through a second time? | `true` |
| Travel Time | Time in seconds of how long it takes to reach this destination. -1 to calculate based on distance Number >= 0 | `-1` |

## Module properties

- `isGlobal = 2`
- `isTriggerActivated = 1`
- `isDisposable = 1`
- `is3DEN = 1`

See [[Module Properties]] for the meaning of these config flags.
