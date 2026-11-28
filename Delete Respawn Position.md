# Delete Respawn Position

**Editor class:** `MEH_ModuleDeleteRespawnPosition`

Removes synchronized vanilla respawn positions.

## Setup

Sync to one or more `ModuleRespawnPosition_F` modules. Optionally sync a trigger to remove them later rather than at mission start.

If no trigger is synchronized, trigger-capable modules generally initialize immediately; when linked, activation is controlled by the trigger.

## Editor attributes

No custom editor attributes.

## Module properties

- `isGlobal = 0`
- `isTriggerActivated = 1`
- `isDisposable = 1`
- `is3DEN = 1`

See [[Module Properties]] for the meaning of these config flags.
