# Vehicle Repair

**Editor class:** `MEH_ModuleVehicleRepair`

Repairs synchronized vehicles on a configurable timer.

## Setup

Sync vehicles. Set delay, repair amount, repair count and whether the first tick happens immediately.

**Implementation note:** Repair Count has the editor property
`ModuleVehiclRepair_RepairCount` (missing an “e” in Vehicle) rather than the
matching module prefix. Check whether the intended count takes effect.

If no trigger is synchronized, trigger-capable modules generally initialize immediately; when linked, activation is controlled by the trigger.

## Editor attributes

| Editor attribute | Purpose | Default |
| --- | --- | --- |
| Vehicle Repair | Time between repair ticks. | `15*60` |
| Repair Count | How many times this module will repair the vehicle. | `1` |
| Repair Percent | Percent to add to the current HP of vehicle parts per tick. | `1` |
| Repair Immediately When Triggered | When this module is triggered, it will immediately repair the vehicle rather than waiting for the delay. Will then continue with delay if repair count allows. You should only use this if using large time delays. | `false` |

## Module properties

- `isGlobal = 0`
- `isTriggerActivated = 1`
- `isDisposable = 1`
- `is3DEN = 1`

See [[Module Properties]] for the meaning of these config flags.
