# Speed Limiter

**Editor class:** `MEH_ModuleSpeedLimiter`

Limits speed on synchronized ground, sea or air vehicles.

## Setup

Sync to the vehicles, enter a speed limit and select whether it affects players, AI or both.

If no trigger is synchronized, trigger-capable modules generally initialize immediately; when linked, activation is controlled by the trigger.

## Editor attributes

| Editor attribute | Purpose | Default |
| --- | --- | --- |
| Speed | The speed that the vehicle will be limited to. 0 to disable.  Number >= 0 | `0` |
| Affect Players | Limits all player speeds in this vehicle. | `true` |
| Affect AI | Limits all AI speeds in this vehicle. | `true` |

## Module properties

- `isGlobal = 0`
- `isTriggerActivated = 1`
- `isDisposable = 1`
- `is3DEN = 1`

See [[Module Properties]] for the meaning of these config flags.
