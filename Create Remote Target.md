# Create Remote Target

**Editor class:** `MEH_ModuleCreateRemoteTarget`

Broadcasts a synchronized object as a remote target to a chosen side.

## Setup

Sync to a vehicle/object, or leave unsynchronized to create a logic target. Set the side and target lifetime.

If no trigger is synchronized, trigger-capable modules generally initialize immediately; when linked, activation is controlled by the trigger.

## Editor attributes

| Editor attribute | Purpose | Default |
| --- | --- | --- |
| Side | Side to share target vehicle via datalink to. Options: 0 = OPFOR, 1 = BLUFOR, 2 = INDEPENDENT, 3 = CIVILIAN. | `1 (BLUFOR)` |
| Length Of Report | How long to share the target on the datalink. | `15*60` |

## Module properties

- `isGlobal = 0`
- `isTriggerActivated = 1`
- `isDisposable = 1`
- `is3DEN = 1`

See [[Module Properties]] for the meaning of these config flags.
