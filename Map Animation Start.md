# Map Animation Start

**Editor class:** `MEH_ModuleMapAnimationStart`

Opens a map and plays a sequence of synchronized [[Map Animation Add]] steps.

## Setup

Sync to the first Add module (and optionally to affected units). Set affected players and final delay; leave Force disabled until a complete chain works.

**Implementation note:** The Affected Units control stores `Side`, but the
callback reads `AffectedUnits`. The selected targeting option may not take
effect. Leave Forced mode disabled until the chain has been verified.

If no trigger is synchronized, trigger-capable modules generally initialize immediately; when linked, activation is controlled by the trigger.

## Editor attributes

| Editor attribute | Purpose | Default |
| --- | --- | --- |
| Forced | Forces the viewers to enter the map and disables movement on map and menus. Can cause a permanent map lock if you don't set up the modules right. Suggested to use when you absolutely know your setup works and is reliable. | `false` |
| Affected Units | Side or synced units to apply the map animation series to. Options: 0 = BLUFOR, 1 = OPFOR, 2 = Independent, 3 = Civilian, 4 = Everyone, 5 = Synced Units. | `5 (Synced Units)` |
| Final Delay | Delay to keep map open after all animations have finished. Suggested to take 'Time Until Start' value from last animation and add your delay to that for a final value. | `3` |

## Module properties

- `isGlobal = 1`
- `isTriggerActivated = 1`
- `isDisposable = 1`
- `is3DEN = 1`

See [[Module Properties]] for the meaning of these config flags.
