# Change Sides

**Editor class:** `MEH_ModuleChangeSides`

Moves synchronized units or groups to another side.

## Setup

Sync the groups or units (or use a synchronized trigger area). Choose whether to change the group or units, target side, and whether players are included.

If no trigger is synchronized, trigger-capable modules generally initialize immediately; when linked, activation is controlled by the trigger.

## Editor attributes

| Editor attribute | Purpose | Default |
| --- | --- | --- |
| Apply To | Defines what units to change. Options: 0 = Groups of Synchronized Objects, 1 = Synchronized Objects Only, 2 = Objects In Synchronized Triggers. | `0 (Groups of Synchronized Objects)` |
| New Side | Side to change units to. Options: 0 = OPFOR, 1 = BLUFOR, 2 = GUER, 3 = CIV. | `0 (OPFOR)` |
| Include Players | Includes players in the side changing process depending on 'ApplyTo'. | `true` |

## Module properties

- `isGlobal = 0`
- `isTriggerActivated = 1`
- `isDisposable = 1`
- `is3DEN = 1`

See [[Module Properties]] for the meaning of these config flags.
