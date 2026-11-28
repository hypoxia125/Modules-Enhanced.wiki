# Vehicle Fuel Coefficient

**Editor class:** `MEH_ModuleVehicleFuelCoef`

Changes fuel consumption on synchronized vehicles.

## Setup

Sync to vehicles and set the coefficient: 0 disables consumption, 1 is normal, and values above 1 use more fuel.

If no trigger is synchronized, trigger-capable modules generally initialize immediately; when linked, activation is controlled by the trigger.

## Editor attributes

| Editor attribute | Purpose | Default |
| --- | --- | --- |
| Fuel Consumption Coefficient | Values larger than 1 increase fuel consumption. Values between 0 and 1 decrease fuel consumption. 0 disables fuel consumption. | `0` |

## Module properties

- `isGlobal = 0`
- `isTriggerActivated = 1`
- `isDisposable = 1`
- `is3DEN = 1`

See [[Module Properties]] for the meaning of these config flags.
