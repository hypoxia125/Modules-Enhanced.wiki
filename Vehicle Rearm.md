# Vehicle Rearm

**Editor class:** `MEH_ModuleVehicleRearm`

Rearms synchronized vehicles on a configurable timer.

## Setup

Sync armed vehicles. Set delay, rearm count and whether the first rearm happens immediately.

If no trigger is synchronized, trigger-capable modules generally initialize immediately; when linked, activation is controlled by the trigger.

## Editor attributes

| Editor attribute | Purpose | Default |
| --- | --- | --- |
| Time Delay | Time (seconds) between vehicle rearms. 0 to disable repeating. (Does not account for reload times) | `5*60` |
| Rearm Tickets | How many times this module will rearm the vehicle. | `1` |
| Rearm Immediately When Triggered | When this module is triggered, it will immediately rearm the vehicle rather than waiting for the delay. Will then continue with delay if rearm count allows. | `false` |

## Module properties

- `isGlobal = 0`
- `isTriggerActivated = 1`
- `isDisposable = 1`
- `is3DEN = 1`

See [[Module Properties]] for the meaning of these config flags.
