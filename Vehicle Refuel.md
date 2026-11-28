# Vehicle Refuel

**Editor class:** `MEH_ModuleVehicleRefuel`

Refuels synchronized vehicles on a configurable timer.

## Setup

Sync vehicles. Set delay, refill amount, refuel count and whether the first refill happens immediately.

If no trigger is synchronized, trigger-capable modules generally initialize immediately; when linked, activation is controlled by the trigger.

## Editor attributes

| Editor attribute | Purpose | Default |
| --- | --- | --- |
| Time Delay | Time (seconds) between vehicle rearms. 0 to disable repeating. | `5*60` |
| Refuel Tickets | How many times this module will refuel the vehicle. | `1` |
| Refuel Percent | Percent to add to the current fuel of the vehicle per tick. | `1` |
| Refuel Immediately When Triggered | When this module is triggered, it will immediately refuel the vehicle rather than waiting for the delay. Will then continue with delay if refuel count allows. You should only use this if using large time delays. | `false` |

## Module properties

- `isGlobal = 0`
- `isTriggerActivated = 1`
- `isDisposable = 1`
- `is3DEN = 1`

See [[Module Properties]] for the meaning of these config flags.
