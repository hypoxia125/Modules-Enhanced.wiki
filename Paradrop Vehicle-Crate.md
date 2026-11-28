# Paradrop Vehicle-Crate

**Editor class:** `MEH_ModuleParadropVehicle`

Spawns a vehicle or supply crate into a parachute drop.

## Setup

Set a valid vehicle class, crew settings and drop/parachute heights. A synchronized trigger controls when the drop begins.

If no trigger is synchronized, trigger-capable modules generally initialize immediately; when linked, activation is controlled by the trigger.

## Editor attributes

| Editor attribute | Purpose | Default |
| --- | --- | --- |
| Vehicle/Crate Classname | Single vehicle or crate classname. | `B_supplyCrate_F` |
| Create Crew | Will create a vehicle crew if a vehicle classname is passed. | `true` |
| Crew Side | Will create a vehicle crew if a vehicle classname is passed. Options: 1 = BLUFOR, 0 = OPFOR, 2 = GUER, 3 = CIVILIAN. | `1 (BLUFOR)` |
| Paradrop Height | Height (ATL) where the object will be dropped from.  Number > Parachute Deployment Height -1 to drop from module height. | `200` |
| Parachute Deployment Height | Height (ATL) where the parachute will be deployed.  Number > 0 | `150` |
| Expression | Code to pass to the object after its creation in scheduled space (spawned). Passed arguments are: [0: Vehicle - Object, 1: Crew - Group] | `true` |

## Module properties

- `isGlobal = 0`
- `isTriggerActivated = 1`
- `isDisposable = 1`
- `is3DEN = 1`

See [[Module Properties]] for the meaning of these config flags.
