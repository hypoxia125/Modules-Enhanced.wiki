# Create Paradrop Troop Transport

**Editor class:** `MEH_ModuleParadropToopTransport`

Adds a safe paradrop action to a synchronized aircraft.

## Setup

Sync to an `Air` vehicle. Set chute opening height, chute type and trailing smoke. Players must board and use the Paradrop action.

## Editor attributes

| Editor attribute | Purpose | Default |
| --- | --- | --- |
| Chute Open Height (AGL) | Sets what height the chute opens AGL. | `100` |
| Chute Type | Sets the type of chute used in the paradrop. Options: 0 = Steerable Parachute, 1 = Non-Steerable Parachute. | `0 (Steerable Parachute)` |
| Trailing Smoke | Options for trailing smoke. Options: 0 = None, 1 = Squad Leader Only, 2 = All Units In Group. | `0 (None)` |

## Module properties

- `isGlobal = 2`
- `isTriggerActivated = 0`
- `isDisposable = 1`
- `is3DEN = 1`

See [[Module Properties]] for the meaning of these config flags.
